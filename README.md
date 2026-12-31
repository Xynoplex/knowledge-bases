# Xynolog knowledge bases

Browse public [Xynolog](https://xynolog.com) knowledge bases you can clone and run with [Xynoros](https://xynoros.com). Each project keeps its sources, annotations and links together in its own Git repository.

## [Synthetic family history](https://github.com/pingel-org/synthetic-family)

Follow four members of the fictional Turner family through biographies, photographs and accounts of life in 19th-century Iowa. Some people, places and events are already marked. Try tracing how a grasshopper plague affected the family.

With [Xynoros installed](https://github.com/Xynoros/docs/blob/main/QUICK-START.md#1-install) and a container runtime running, start the example with a local model.

```sh
git clone https://github.com/pingel-org/synthetic-family.git
cd synthetic-family
xynoros start --config ollama-gemma
```

On the first run, create an account with your own email address. Then sign in and search the collection.

```sh
xynoros useradd --email you@example.com
xynoros login
xynoros match --search "grasshopper"
```

Run `xynoros stop` when you finish. The [project README](https://github.com/pingel-org/synthetic-family#quick-start) also covers hosted models and GitHub Codespaces.

## Start your own

Use the [Xynoros Quick Start](https://github.com/Xynoros/docs/blob/main/QUICK-START.md) to create a knowledge base with one paper, or start with the [empty template](https://github.com/Xynoros/kb-template) on GitHub.

## Suggest a knowledge base

[Open an issue](https://github.com/Xynoplex/knowledge-bases/issues/new) with the public repository URL, a short description of the collection and instructions for running it. Include one thing a visitor can try.
