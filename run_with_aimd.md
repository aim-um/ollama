# Instructions to run

## Start aimd server

* Clone the aimd repository
```
git clone https://github.com/aim-um/ai-manager.git
```
* Move to branch `go-module`
* Build and start the docker container using the version of the file in this branch 
* Generate go protos:
```
./scripts/generate_proto.sh
```
* Start the server:
```
./scripts/start_aimd.sh
```
* You may need to export the go path:
```
export PATH=$PATH:/usr/local/go/bin
```

## Start ollama server

* Clone the ollama repo such that it is in the same directory as the aimd repo
```
git clone https://github.com/aim-um/ollama.git
```
* Move to the branch called `aimd-ollama`
* Use the default ollama instructions to build it: https://github.com/ollama/ollama/blob/main/docs/development.md

* Run this server:
```
go run . serve
```

* Pull the models that you need. For eg:
```
go run . pull mistral:7b
go run . pull codellama:7b
go run . pull nomic-embed-text
```

## Start tabby server

* Clone the tabby repo
```
git clone https://github.com/TabbyML/tabby.git
```

* Build tabby from source by following the guide provided: https://github.com/ollama/ollama/blob/main/docs/development.md

* Create a config file at `~/.tabby/config.toml` to run tabby with ollama mentioning model details:
```
[model.chat.http]
kind = "openai/chat"
model_name = "mistral:7b"
api_endpoint = "http://localhost:11434/v1"

[model.completion.http]
kind = "ollama/completion"
model_name = "codellama:7b"
api_endpoint = "http://localhost:11434"
prompt_template = "<PRE> {prefix} <SUF>{suffix} <MID>"

# Optional: Embedding model for semantic search
[model.embedding.http]
kind = "ollama/embedding"
model_name = "nomic-embed-text"
api_endpoint = "http://localhost:11434"
```
* Start the tabby server:
```
./target/release/tabby serve --device cuda
```

* The updated docker container forwards the port 8080 in the container to the machine it is running on. If that is a remote machine, establish port forwarding from that machine to your local machine. This can be done by adding flag `-L 8080:localhost:8080` to your ssh command.

* Follow this guide: https://tabby.tabbyml.com/docs/quick-start/register-account/ to connect the tabby-ollama-aimd server to the IDE on your local machine.




