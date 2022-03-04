## Requirements

1. docker-compose installed
2. an AWS account configured to be used with awscli with attached the policy `arn:aws:iam::aws:policy/ReadOnlyAccess`
3. Golang (>= 1.18) installed

## Setup

3. Clone the repository

```bash
git clone --depth=1 https://github.com/primait/nuvola.git; cd nuvola
```

2. Create and edit, if required, the `.env` file to set your DB username/password/URL.

```bash
cp .env_example .env;
```

3. Start the Neo4j docker instance if you don't have any instance installed on your machine (this is the suggest way to start using nuvola)

```bash
make start
```

4. Compile the tool; the output is a binary with the name `nuvola`

```bash
make build
```

5. _OPTIONAL_: install [Neo4j Browser](https://neo4j.com/docs/operations-manual/current/installation/neo4j-browser/) to easily navigate the graph.

6. _OPTIONAL_: cross-compile the binary for other platforms:

```bash
make compile
```
