Usage examples of the Python-based NBD client found in this repo, `python_nbd_client.py`.

Query block status and use structured read for a given extent:
```python
from python_nbd_client import PythonNbdClient
import sys
import logging
import python_nbd_client

logging.basicConfig(level=logging.WARNING)
print('Usage: test.py <NBD Unix domain socket> <offset> <length>')
nbd_socket = sys.argv[1]
offset = int(sys.argv[2])
length = int(sys.argv[3])

exportname = ''
c = PythonNbdClient(address=nbd_socket, exportname=exportname, unix=True, use_tls=False, connect=False)

c.negotiate_structured_reply()

print('getting block size info:')
print(c.request_info(exportname, [python_nbd_client.NBD_INFO_BLOCK_SIZE]))
print('list of all meta contexts:')
print(c.list_meta_contexts(exportname, []))
context = 'base:allocation'
print('selecting metadata context: ' + context)
print(c.set_meta_contexts(exportname, [context]))

c.connect(exportname)

print('Querying block status at offset %d for length %d' % (offset, length))
print(list(c.query_block_status(offset, length)))

print('Reading %d bytes from offset %d' % (length, offset))
print(list(c.read(offset, length)))

c.close()
```

Discover where the holes and data are in an export:
```python
import python_nbd_client
from python_nbd_client import PythonNbdClient
import sys
import logging

logging.basicConfig(level=logging.WARNING)
print('Usage: inspect.py <NBD Unix domain socket>')
nbd_socket = sys.argv[1]

exportname = ''

max_request_len = 2 ** 25
max_request_len = max_request_len - (max_request_len % 512)

def chunk_to_extent(chunk):
	reply_type = chunk['reply_type']
	offset = None
	length = None
	if reply_type == python_nbd_client.NBD_REPLY_TYPE_OFFSET_DATA:
		reply_type = 'DATA'
		offset = chunk['offset']
		length = len(chunk['data'])
	elif reply_type == python_nbd_client.NBD_REPLY_TYPE_OFFSET_HOLE:
		reply_type = 'HOLE'
		offset = chunk['offset']
		length = chunk['hole_size']
	else:
		raise Exception('Unexpected chunk: {}'.format(chunk))
	return {'reply_type':reply_type, 'offset':offset, 'length':length}

def print_extent(extent):
	reply_type = extent['reply_type']
	length = extent['length']
	offset = extent['offset']
	print( '{}: {} bytes: {} - {}'.format(reply_type, length, offset, offset + length))

def to_extents(chunks):
	for chunk in chunks:
		yield chunk_to_extent(chunk)

def merge_extents(extents):
	last = None
	for extent in extents:
		if last is not None and last['reply_type'] == extent['reply_type']:
			if last['offset'] + last['length'] == extent['offset']:
				last = {'reply_type':last['reply_type'],'length':(last['length'] + extent['length']),'offset':last['offset']}
			else:
				yield last
				last = extent
		else:
			if last is not None:
				yield last
			last = extent
	if last is not None:
		yield last

def get_chunks(c):
	size = c.get_size()
	for offset in range(0, size, max_request_len):
		request_len = min(size - offset, max_request_len)
		for chunk in c.read(offset, request_len):
			yield chunk

with PythonNbdClient(address=nbd_socket, exportname=exportname, unix=True, use_tls=False, connect=False) as c:
	c.negotiate_structured_reply()
	c.connect(exportname)

	size = c.get_size()
	print('size: {} bytes'.format(size))

	data = 0
	holes = 0
	
	extents = merge_extents(to_extents(get_chunks(c)))
	for extent in extents:
		print_extent(extent)
		if extent['reply_type'] == python_nbd_client.NBD_REPLY_TYPE_OFFSET_DATA:
			data+=extent['length']
		elif extent['reply_type'] == python_nbd_client.NBD_REPLY_TYPE_OFFSET_HOLE:
			holes+=extent['length']

	print('size: {} data: {} holes: {}'.format(size, data, holes))
```

Discover the allocated extents using the block status NBD extension:
```python
import python_nbd_client
from python_nbd_client import PythonNbdClient
import sys
import logging

logging.basicConfig(level=logging.WARNING)
print('Usage: extents.py <NBD Unix domain socket>')
nbd_socket = sys.argv[1]

exportname = ''

max_request_len = 2 ** 32 - 1
max_request_len = max_request_len - (max_request_len % 512)

def get_extents(c):
	size = c.get_size()
	offset = 0
	while offset < size:
		request_len = min(max_request_len, size - offset)
		for s in c.query_block_status(offset, request_len):
			if s['reply_type'] & python_nbd_client.NBD_REPLY_TYPE_ERROR_BIT != 0:
				raise Exception(s)
			if s['reply_type'] != python_nbd_client.NBD_REPLY_TYPE_BLOCK_STATUS:
				raise Exception('Unexpected reply type: {}'.format(s))
			descriptors = s['descriptors']
			for d in descriptors:
				(length, flags) = d
				yield {'offset':offset, 'length':length, 'flags':flags}
				offset += length

def merge_extents(extents):
	last = None
	for extent in extents:
		if last is not None and last['flags'] == extent['flags']:
			if last['offset'] + last['length'] == extent['offset']:
				last = {'offset':last['offset'],'length':(last['length']+extent['length']),'flags':last['flags']}
			else:
				yield last
				last = extent
		else:
			if last is not None:
				yield last
			last = extent
	if last is not None:
		yield last

with PythonNbdClient(address=nbd_socket, exportname=exportname, unix=True, use_tls=False, connect=False) as c:
	c.negotiate_structured_reply()

	print('getting block size info:')
	print(c.request_info(exportname, [python_nbd_client.NBD_INFO_BLOCK_SIZE]))

	print('list of all meta contexts:')
	print(c.list_meta_contexts(exportname, []))

	context = 'base:allocation'
	print('selecting metadata context: ' + context)
	print(c.set_meta_contexts(exportname, [context]))

	c.connect(exportname)

	size = c.get_size()
	print('size: {} bytes'.format(size))

	data = 0
	holes = 0
	zeroes = 0

	for e in merge_extents(get_extents(c)):
		offset = e['offset']
		flags = e['flags']
		length = e['length']
		hole = flags & 1
		zero = flags & 3
		if hole:
			assert(zero)
			holes += length
		elif zero:
			zeroes += length
		else:
			assert(flags == 0)
			data += length
		print('{}: {} bytes: {} - {}'.format(flags, length, offset, length + offset))

	print('size: {} data: {} zeroes: {} holes: {}'.format(size, data, zeroes, holes))
```