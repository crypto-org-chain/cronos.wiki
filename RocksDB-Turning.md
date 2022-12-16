## DB Size

Let's focus on db size issue of archive nodes.

### Delete Orphan Records

Using compaction filter to delete orphan records ([cmd in cronosd](https://github.com/crypto-org-chain/cronos/pull/788)), which can save around 24% db size, it has no effect on main operations, but pruning old version won't work anymore, we'll provide new tools to do pruning without relying on those orphan records.

### Offline Compaction

By default the sst file sizes are capped at 65m, so we end up with big number of sst files, before we turn the options in the binary, we can do offline compaction to rewrite the sst files with more efficient parameters:

- Bigger file size: 300+M
- Bigger block size: 32k
- Higher compression: zstd with preset dictionary, need rocksdb v7 ([cronos PR](https://github.com/crypto-org-chain/cronos/pull/793))

It can be done using rocksdb's builtin `ldb` like this:

```
ldb compact --db=application.db --file_size=340787200 --block_size=32768 --compression_type=zstd --compression_max_dict_bytes=112640
``` 


[^1]: 
[^2]: 