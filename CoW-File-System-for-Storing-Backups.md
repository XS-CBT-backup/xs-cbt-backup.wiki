|                             | [Zbox]                   | [Btrfs]    |
| --------------------------- | ------------------------ | ------------------------ |
| Deduplication    | :heavy_check_mark: Built-in, :heavy_check_mark: [probably inband (synchronous)](https://docs.rs/zbox/0.1.3/zbox/struct.File.html#writing) ❔, :heavy_check_mark: content-based data chunk and whole-file deduplication | [Tools](https://btrfs.wiki.kernel.org/index.php/Deduplication) for batch (out of band), :heavy_check_mark: content-based data chunk and whole-file deduplication  |
| Encrypttion      | :heavy_check_mark:       | ❔       |
| COW semantics               | :heavy_check_mark:       | :heavy_check_mark:  |
| ACID Transaction            | :heavy_check_mark:       | ❔ [CoW snapshots are atomic](https://btrfs.wiki.kernel.org/index.php/Incremental_Backup)  |
| Query File Checksum          | ❔       | :heavy_multiplication_x: See https://stackoverflow.com/questions/32761299/btrfs-ioctl-get-file-checksums-from-userspace https://www.spinics.net/lists/linux-btrfs/msg41687.html https://unix.stackexchange.com/questions/191754/how-do-i-view-the-btrfs-checksum-of-a-file  |
| Programming Language-Independent | :heavy_multiplication_x:  |:heavy_check_mark:   |
| Windows Support | :heavy_multiplication_x: not yet | :heavy_multiplication_x:  |
| Sparse Files | ❔ | :heavy_check_mark:  yes, using `truncate` https://wiki.archlinux.org/index.php/Sparse_file |

Advantages of using a CoW filesystem: 
* We do not need to coalesce the incremental backups ourselves. We get it for free.
* We can remove easily intermediate backups by just deleting the corresponding files.
* We can immediately checksum the whole VDI without having to do coalescing, and compare it to the checksum on the server side. This provides extra safety, and ensures the integrity of the backups.
* We get data chunk deduplication for free. This means that if there is some duplication in the VDI's data itself, hopefully we'll use even less space than the physical size of the VDI.

[Zbox]: https://github.com/zboxfs/zbox
[Btrfs]: https://btrfs.wiki.kernel.org/index.php/Main_Page