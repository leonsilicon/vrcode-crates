# Compiled crates

GitHub compiles the public Rust crates that our apps use, so that our Macs don't have to. Each folder is an empty package
that depends on the outside crates of one app, with their exact versions, features and compiler settings. The workflow
compiles them with [mbx](https://github.com/leonsilicon/mbx) and publishes its cache as a release:

    zstd -d -c quest.tar.zst > quest.tar && mbx cache import quest.tar

The folders are generated. There is no code of ours in here.
