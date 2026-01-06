create project folder and model
Project E:\Projects\Robist-Ventures\AI_Projcets\LocalThink.ai\models

```bash
docker rm -f local-ai 2>nul

docker run -p 8080:8080 --name local-ai \
  -v "E:/Projects/Robist-Ventures/AI_Projcets/LocalThink.ai/models:/models" \
  -ti localai/localai:latest \
  local-ai run huggingface://TheBloke/phi-2-GGUF/phi-2.Q4_K_M.gguf
```

You should see something like :

```txt

Jan 04 17:58:28 INFO  [startup] imported model model="phi-2.Q4_K_M.gguf" url="huggingface://TheBloke/phi-2-GGUF/phi-2.Q4_K_M.gguf"
Jan 04 17:58:28 ERROR error installing models error=no importer matched for run
failed to discover model config: no importer matched for local-ai
failed to discover model config: %!w(<nil>)
Jan 04 17:59:11 INFO  Using forced capability run file capabilityRunFile="/run/localai/capability" capability="default\n" env=""
Jan 04 17:59:11 INFO  Preloading models path="//models"

  Model name: phi-2.Q4_K_M.gguf



  Imported from huggingface://TheBloke/phi-2-GGUF/phi-2.Q4_K_M.gguf
```

```bash
curl http://localhost:8080/v1/models
```

output : {"object":"list","data":[{"id":"phi-2.Q4_K_M.gguf","object":"model"}]}

restart the docker

```bash
docker restart local-ai
docker logs -f local-ai
```

in another tab

```bash
curl http://localhost:8080/v1/chat/completions \
 -H "Content-Type: application/json" \
 -d '{
"model": "phi-2.Q4_K_M.gguf",
"messages": [
{ "role": "user", "content": "Explain what LocalThink.ai is in one sentence." }
]
}'
```
