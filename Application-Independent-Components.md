This is a list of components that can be reused in other projects requiring no or minimal modifications. Instructions for adapting each component will be provided in its associated wiki page.

### Database Management:
_DALQueue_ - independent<br>
_DALCache_ - independent<br>
_DALDistributedCache_ - TODO <br>
_DALMigrator_ - TODO <br>
_DatabaseManager_ - includes server-specific internal API (can be easily adapted/removed)<br>

### Low-level Networking:
_[Connection](https://github.com/sndnv/Syn/wiki/Connection)_ - independent<br>
_[ConnectionManager](https://github.com/sndnv/Syn/wiki/ConnectionManager)_ - independent<br>

### High-level Networking:
//TODO

### Instruction Management:
The entire management subsystem is completely independent (up to and including commit [6763c46](https://github.com/sndnv/Syn/commit/6763c465d44ac74ae2b779f76d5b43cb3f27aec6) from 22.12.14).

### Security:
_[HashGenerator](https://github.com/sndnv/Syn/wiki/HashGenerator)_ - independent<br>
_[SaltGenerator](https://github.com/sndnv/Syn/wiki/SaltGenerator)_ - independent<br>
_[KeyGenerator](https://github.com/sndnv/Syn/wiki/KeyGenerator)_ - independent<br>
_Containers_ - independent<br>

### Storage
_[DiskDataPool](https://github.com/sndnv/Syn/wiki/DiskDataPool)_ - independent<br>
_[MemoryDataPool](https://github.com/sndnv/Syn/wiki/MemoryDataPool)_ - independent<br>
_[PoolAggregator](https://github.com/sndnv/Syn/wiki/PoolAggregator)_ - independent<br>

### Utilities:
_[ThreadPool](https://github.com/sndnv/Syn/wiki/ThreadPool)_ - independent<br>
_[FileLogger](https://github.com/sndnv/Syn/wiki/FileLogger)_ - independent<br>