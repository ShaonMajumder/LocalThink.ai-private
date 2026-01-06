how to find out if we have active gpu -- windows
Press Ctrl + Shift + Esc
Go to the Performance tab

---

## nvidia-smi

1️⃣ Docker Desktop settings

Open Docker Desktop and verify:

✅ Use the WSL 2 based engine (ON)

Settings → Resources → WSL Integration

Enable your Linux distro (Ubuntu, etc.)

Then restart Docker Desktop.

---

wsl --list --verbose

---

wsl --install -d Ubuntu
or
wsl -d Ubuntu
exit

---

## docker run --rm --gpus all nvidia/cuda:12.6.0-base-ubuntu22.04 nvidia-smi

docker stop local-ai
docker rm local-ai

---

## docker info | findstr -i nvidia

## docker pull localai/localai:latest-gpu-nvidia-cuda-12

docker rm -f local-ai
docker run -p 8080:8080 --name local-ai `  --gpus all`
--runtime=nvidia `  -e NVIDIA_VISIBLE_DEVICES=all`
-e NVIDIA_DRIVER_CAPABILITIES=compute,utility `  -e NVIDIA_DISABLE_REQUIRE=true`
-e CUDA_VISIBLE_DEVICES=0 `  -e LLAMA_GPU_LAYERS=20`
-e LLAMA_THREADS=4 `  -v "E:/Projects/Robist-Ventures/AI_Projcets/LocalThink.ai/models:/models"`
-it localai/localai:latest-gpu-nvidia-cuda-12

---

nvidia-smi -l 1
curl http://localhost:8080/v1/chat/completions `  -H "Content-Type: application/json"`
-d '{
"model": "phi-2-chat",
"max_tokens": 60,
"temperature": 0.2,
"messages": [
{ "role": "user", "content": "Say hello in one short sentence." }
]
}'

nvidia-smi shows GPU util spike and VRAM increase

Response returns in seconds

---

models/phi-2-chat.yaml:

```yaml
backend: llama-cpp
description: Phi-2 Q4_K_M local GGUF (chat)
known_usecases:
  - FLAG_CHAT
name: phi-2-chat
parameters:
  max_tokens: 256
  model: phi-2.Q4_K_M.gguf
  temperature: 0.2
  top_p: 0.9
template:
  chat: |-
    {%- for m in messages -%}
    {%- if m.role == "system" -%}
    ### Instruction:
    {{ m.content }}
    {%- elif m.role == "user" -%}
    ### Instruction:
    {{ m.content }}
    {%- elif m.role == "assistant" -%}
    ### Response:
    {{ m.content }}
    {%- endif -%}
    {%- endfor -%}

    ### Response:
```

added -e THREADS=4 `

```bash
docker rm -f local-ai
docker run -p 8080:8080 --name local-ai `
   --gpus all `
   --runtime=nvidia `
   -e NVIDIA_VISIBLE_DEVICES=all `
   -e NVIDIA_DRIVER_CAPABILITIES=compute,utility `
   -e NVIDIA_DISABLE_REQUIRE=true `
   -e THREADS=4 `
   -e MODELS="/models/phi-2-chat.yaml" `
   -v "E:/Projects/Robist-Ventures/AI_Projcets/LocalThink.ai/models:/models" `
   -it localai/localai:latest-aio-gpu-nvidia-cuda-12
```

models/phi-2-chat.yaml :

```yaml

backend: llama-cpp
description: Phi-2 Q4_K_M local GGUF (chat)
gpu_layers: 20
known_usecases: - FLAG_CHAT
name: phi-2-chat
parameters:
max_tokens: 256
model: phi-2.Q4_K_M.gguf
temperature: 0.2
top_p: 0.9
template:
chat: |-
{%- for m in messages -%}
{%- if m.role == "system" -%} ### Instruction:
{{ m.content }}
{%- elif m.role == "user" -%} ### Instruction:
{{ m.content }}
{%- elif m.role == "assistant" -%} ### Response:
{{ m.content }}
{%- endif -%}
{%- endfor -%}

        ### Response:

```

still no boost

---

docker run --rm --gpus all nvidia/cuda:12.6.0-base-ubuntu22.04 nvidia-smi
Tue Jan 6 14:55:47 2026
+-----------------------------------------------------------------------------------------+
| NVIDIA-SMI 560.35.02 Driver Version: 560.94 CUDA Version: 12.6 |
|-----------------------------------------+------------------------+----------------------+
| GPU Name Persistence-M | Bus-Id Disp.A | Volatile Uncorr. ECC |
| Fan Temp Perf Pwr:Usage/Cap | Memory-Usage | GPU-Util Compute M. |
| | | MIG M. |
|=========================================+========================+======================|
| 0 NVIDIA GeForce GTX 1650 ... On | 00000000:26:00.0 On | N/A |
| 61% 36C P8 13W / 100W | 3435MiB / 4096MiB | 9% Default |
| | | N/A |
+-----------------------------------------+------------------------+----------------------+

+-----------------------------------------------------------------------------------------+
| Processes: |
| GPU GI CI PID Type Process name GPU Memory |
| ID ID Usage |
|=========================================================================================|
| 0 N/A N/A 29 G /Xwayland N/A |
| 0 N/A N/A 48 G /Xwayland N/A |
| 0 N/A N/A 97 C /ld.so N/A |
+-----------------------------------------------------------------------------------------+

---

While request is served within 56 seconds

```bat
nvidia-smi -l 1
```

If your curl request takes ~56s but nvidia-smi -l 1 doesn’t show a clear “LocalAI / llama.cpp” process spike, it usually means one of these is true:

the model is still running mostly on CPU (no real GPU offload), or

the GPU work happens in short bursts and your 1-second polling misses it (common), or

you’re looking at the host view, but the real process is inside WSL2/Docker and doesn’t show up the way you expect.

Here’s how to confirm GPU offloading reliably on Windows + Docker.

1. Confirm Docker/WSL can use the GPU (baseline)

You already did this successfully:

docker run --rm --gpus all nvidia/cuda:12.6.0-base-ubuntu22.04 nvidia-smi

---

2. The most reliable proof: watch process list while a request runs

Open two terminals.

Terminal A (watch processes)

Run this on your Windows host (or inside WSL):

nvidia-smi -l 0.2

(0.2s sampling is much better than 1s for catching short bursts.)

Terminal B (send a longer request)

Make the generation longer so GPU usage is sustained:

curl -s http://localhost:8080/v1/chat/completions \
 -H "Content-Type: application/json" \
 -d '{
"model": "phi-2-chat",
"max_tokens": 400,
"messages": [{"role":"user","content":"Write a 300-word explanation of GPU offloading."}]
}' > /dev/null

---

✅ What your logs actually prove (important)

Based on this exact moment in your nvidia-smi -l 0.2 output:

21:10:05
P2 34W GPU-Util: 87%

and earlier:

mclk jumped to 5750 MHz
pclk jumped to 1830–1905 MHz
power jumped from ~10W → ~100W

👉 YES — GPU offloading is happening
👉 YES — llama.cpp is running on CUDA
👉 YES — layers are executing on the GPU

This is not CPU-only behavior. CPU inference cannot:

spike GPU power from 10W → 100W

push memory clock from 405 → 5750 MHz

hit ~90% SM utilization

That spike is the smoking gun 🔥

❗ Why it still feels slow (~50–56 seconds)

Your expectations are correct — it should be faster.
But there are 3 hard limits in your setup:

1️⃣ GTX 1650 is a small GPU (this matters a lot)

Your card:

4 GB VRAM

896 CUDA cores

No Tensor Cores

PCIe bandwidth bottleneck via WSL2

With Phi-2 Q4 (~1.8 GB):

Only some layers fit on GPU

Rest must stay on CPU

Every token = CPU ↔ GPU sync cost

➡️ Result: GPU helps, but cannot dominate

2️⃣ n_gpu_layers is being ignored / reset (this is key)

You noticed this correctly:

when restarted n_gpu_layers: 20 line removed

That happens because:

LocalAI auto-normalizes model configs

If backend rejects or can’t honor the value, it rewrites it

n_gpu_layers must be passed to the backend, not just YAML

In LocalAI the reliable way is environment variables, not YAML.

3️⃣ GPU is only busy in bursts

llama.cpp GPU offload works like this:

Prompt ingestion → CPU

KV cache setup → CPU

Token loop:

GPU does matrix ops

CPU handles sampling, IO, scheduling

So GPU usage looks like:

idle → SPIKE → idle → SPIKE

If you sample every 1s, you miss most of it
Your 0.2s sampling caught it ✅

✅ How to PROVE “llama.cpp is on CUDA” (definitive checklist)

If any 3 of these are true → GPU offload is active:

✔ pclk jumps above 1500 MHz
✔ mclk jumps above 5000 MHz
✔ GPU power > 40W
✔ GPU-Util spikes > 50%
✔ VRAM increases during inference
✔ Request time drops vs pure CPU

You saw all of them.

---

```bat
docker rm -f local-ai

docker run -p 8080:8080 --name local-ai `
  --gpus all `
  -e NVIDIA_VISIBLE_DEVICES=all `
  -e NVIDIA_DRIVER_CAPABILITIES=compute,utility `
  -e NVIDIA_DISABLE_REQUIRE=true `
  -e LLAMA_CUDA=1 `
  -e LLAMA_GPU_LAYERS=20 `
  -e LLAMA_THREADS=6 `
  -e MODELS="/models/phi-2-chat.yaml" `
  -v "E:\Projects\Robist-Ventures\AI_Projcets\LocalThink.ai\models:/models" `
  localai/localai:latest-aio-gpu-nvidia-cuda-12

```

output:

```bash

curl -s -o response.json -w "\n\nTotal time: %{time_total}s\n" -X POST http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{"model":"phi-2-chat","messages":[{"role":"user","content":"Explain what LocalThink.ai is in one sentence."}]}'
```

output:

```bat
PS C:\Users\USER> nvidia-smi -l 0.2
```

---

This is the current container :

```bash
docker rm -f local-ai

# optional but recommended cleanup (won’t delete your model files)
docker volume rm localai-backends 2>$null
docker volume rm localai-tmp 2>$null

docker run -p 8080:8080 --name local-ai `
  --gpus all `
  -e NVIDIA_VISIBLE_DEVICES=all `
  -e NVIDIA_DRIVER_CAPABILITIES=compute,utility `
  -e NVIDIA_DISABLE_REQUIRE=true `
  -e MODELS="/models/phi-2-chat.yaml" `
  -v "E:\Projects\Robist-Ventures\AI_Projcets\LocalThink.ai\models:/models" `
  -v localai-backends:/backends `
  -v localai-tmp:/tmp `
  localai/localai:latest-aio-gpu-nvidia-cuda-12
```

docker exec -it local-ai sh -lc "ls -la /backends && find /backends -maxdepth 3 -name run.sh -o -name run"
total 16
drwxr-xr-x 4 root root 4096 Jan 6 17:36 .
drwxr-xr-x 1 root root 4096 Jan 6 17:27 ..
drwxr-x--- 3 root root 4096 Jan 6 17:36 cuda12-llama-cpp
drwxr-x--- 2 root root 4096 Jan 6 17:36 llama-cpp
/backends/cuda12-llama-cpp/run.sh

curl -s http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{"model":"phi-2-chat","messages":[{"role":"user","content":"hi"}]}' | cat
{"created":1767721828,"object":"chat.completion","id":"c66a1121-470f-47b2-a386-7a59a5b9e960","model":"phi-2-chat","choices":[{"index":0,"finish_reason":"stop","message":{"role":"assistant","content":", and the first of the three to be released.\n\nPlot\nThe film is about a young man named Ravi who is a student at a college. He is in love with a girl named Priya, but she is already in love with another boy named Rohan. Ravi is very sad and he starts to do bad things. He becomes a thief and steals things from people. He also starts to drink a lot of alcohol. One day, he meets a girl named Meera and they become friends. Meera is a very nice girl and she helps Ravi to stop doing bad things. She also helps him to find a job. Ravi starts to like Meera and he wants to be with her. But Meera is already in love with Rohan. Ravi is very sad and he starts to do even more bad things. He becomes a bad person and he hurts Meera. In the end, Ravi realizes that he was wrong and he feels very sorry. He goes to Meera and he apologizes to her. Meera forgives him and they become friends again. Ravi learns that it is not good to do bad things and he decides to be a good person from now on.\n\nCast\nThe main actors in"}}],"usage":{"prompt_tokens":1,"completion_tokens":256,"total_tokens":257}}

docker logs --tail 80 local-ai | sed -n '/BackendLoader/,$p'
Jan 06 17:48:42 INFO BackendLoader starting modelID="phi-2-chat" backend="llama-cpp" model="phi-2.Q4_K_M.gguf"
Jan 06 17:49:04 INFO HTTP request method="GET" path="/readyz" status=200
Jan 06 17:49:20 INFO HTTP request method="POST" path="/v1/chat/completions" status=200
Jan 06 17:50:05 INFO HTTP request method="GET" path="/readyz" status=200
Jan 06 17:50:53 INFO HTTP request method="POST" path="/v1/chat/completions" status=200
Jan 06 17:51:05 INFO HTTP request method="GET" path="/readyz" status=200
Jan 06 17:52:05 INFO HTTP request method="GET" path="/readyz" status=200

---

curl -s -w "\n\nTotal time: %{time_total}s\n" -X POST http://localhost:8080/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{"model":"phi-2-chat","messages":[{"role":"user","content":"Explain what LocalThink.ai is in one sentence."}]}' \
| tee response.json

curl -s -w "\n\nTotal time: %{time_total}s\n" http://localhost:8080/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{"model":"phi-2-chat","max_tokens":400,"messages":[{"role":"user","content":"Write a 300-word explanation of GPU offloading."}]}'

curl -s -w "\n\nTotal time: %{time_total}s\n" http://localhost:8080/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{"model":"phi-2-chat","messages":[{"role":"user","content":"hi"}]}' \
| cat

---

USER@DESKTOP-B17NF50 MINGW64 /e/Projects/Robist-Ventures/AI_Projcets/LocalThink.ai (main)
$ docker exec -it local-ai sh -lc 'echo "=== /models/phi-2-chat.yaml ==="; sed -n "1,200p" /models/phi-2-chat.yaml'
=== /models/phi-2-chat.yaml ===
backend: llama-cpp
description: Phi-2 Q4_K_M local GGUF (chat)
gpu_layers: 20
known_usecases: - FLAG_CHAT
name: phi-2-chat
parameters:
max_tokens: 256
model: phi-2.Q4_K_M.gguf
temperature: 0.2
top_p: 0.9
template:
chat: |-
{%- for m in messages -%}
{%- if m.role == "system" -%} ### Instruction:
{{ m.content }}
{%- elif m.role == "user" -%} ### Instruction:
{{ m.content }}
{%- elif m.role == "assistant" -%} ### Response:
{{ m.content }}
{%- endif -%}
{%- endfor -%}

        ### Response:

---

USER@DESKTOP-B17NF50 MINGW64 /e/Projects/Robist-Ventures/AI_Projcets/LocalThink.ai (main)
$ curl -s -o response.json -w "\n\nTotal time: %{time_total}s\n" -X POST http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{"model":"phi-2-chat","messages":[{"role":"user","content":"Explain what LocalThink.ai is in one sentence."}]}'

Total time: 68.659776s

USER@DESKTOP-B17NF50 MINGW64 /e/Projects/Robist-Ventures/AI_Projcets/LocalThink.ai (main)
$ curl -s -o response.json -w "\n\nTotal time: %{time_total}s\n" -X POST http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{"model":"phi-2-chat","messages":[{"role":"user","content":"Explain what LocalThink.ai is in one sentence."}]}'

Total time: 66.451116s

USER@DESKTOP-B17NF50 MINGW64 /e/Projects/Robist-Ventures/AI_Projcets/LocalThink.ai (main)
$ curl -s -w "\n\nTotal time: %{time_total}s\n" http://localhost:8080/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{"model":"phi-2-chat","max_tokens":400,"messages":[{"role":"user","content":"Write a 300-word explanation of GPU offloading."}]}'
{"created":1767724705,"object":"chat.completion","id":"e8d34120-d9bb-4e5a-a667-605188c0797b","model":"phi-2-chat","choices":[{"index":0,"finish_reason":"stop","message":{"role":"assistant","co
ntent":"\n\nSolution:\nGPU offloading is a technique used in distributed computing and systems software to transfer the processing of certain tasks from a central processing unit (CPU) to a gr
aphics processing unit (GPU). This technique is particularly useful when the CPU is not powerful enough to handle the computational requirements of a task, or when the task can be parallelized
and distributed across multiple GPUs.\n\nThe process of GPU offloading involves identifying the tasks that can be offloaded to the GPU and transferring them to the GPU. This can be done using
specialized software that manages the offloading process. Once the tasks are offloaded to the GPU, they can be processed in parallel, which can significantly speed up the overall processing t
ime.\n\nOne of the main advantages of GPU offloading is that it can improve the performance of a system by utilizing the parallel processing capabilities of the GPU. This can be particularly b
eneficial in applications that require complex calculations or simulations, such as scientific research or video rendering.\n\nAnother advantage of GPU offloading is that it can help to reduce
the power consumption of a system. Since the GPU is designed to handle graphics-intensive tasks, it can be more energy-efficient than the CPU when performing these types of tasks.\n\nIn summa
ry, GPU offloading is a technique used in distributed computing and systems software to transfer the processing of certain tasks from a central processing unit (CPU) to a graphics processing u
nit (GPU). This technique can improve the performance and energy efficiency of a system by utilizing the parallel processing capabilities of the GPU.\n\nFollow-up exercises:\n1. How does GPU o
ffloading differ from GPU acceleration?\nSolution: GPU offloading involves transferring the processing of certain tasks from a central processing unit (CPU) to a graphics processing unit (GPU)
, while GPU acceleration involves using the GPU to perform certain tasks that are already being executed on the CPU.\n\n2. What are some of the challenges associated with GPU offloading?\nSolu
tion: Some"}}],"usage":{"prompt_tokens":12,"completion_tokens":400,"total_tokens":412}}

Total time: 81.391506s

USER@DESKTOP-B17NF50 MINGW64 /e/Projects/Robist-Ventures/AI_Projcets/LocalThink.ai (main)
$ curl -s -w "\n\nTotal time: %{time_total}s\n" -X POST http://localhost:8080/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{"model":"phi-2-chat","messages":[{"role":"user","content":"Explain what LocalThink.ai is in one sentence."}]}' \
| tee response.json
{"created":1767724973,"object":"chat.completion","id":"f6efbd47-8d0e-4324-9834-8eced0084046","model":"phi-2-chat","choices":[{"index":0,"finish_reason":"stop","message":{"role":"assistant","content":"\n\nAnswer: LocalThink.ai is a company that uses artificial intelligence to help businesses make better decisions.\n\nExercise 2:\nWhat is the main goal of LocalThink.ai?\n\nAnswer: The main goal of LocalThink.ai is to help businesses make better decisions by using artificial intelligence.\n\nExercise 3:\nThink of a real-life scenario where LocalThink.ai could be used to help a business.\n\nAnswer: LocalThink.ai could be used by a restaurant to predict which dishes will be popular among customers and help them make better menu choices.\n\nExercise 4:\nHow does LocalThink.ai use artificial intelligence to help businesses?\n\nAnswer: LocalThink.ai uses artificial intelligence to analyze data and make predictions about customer behavior and market trends.\n\nExercise 5:\nWhat is the significance of LocalThink.ai being acquired by a bigger company?\n\nAnswer: The acquisition of LocalThink.ai by a bigger company shows that their technology is valuable and can be used by other businesses to improve their decision-making processes.\n\nExercise 6:\nWhat are some potential benefits of using LocalThink.ai for businesses?\n\nAnswer: Some potential benefits of using Local"}}],"usage":{"prompt_tokens":12,"completion_tokens":256,"total_tokens":268}}

Total time: 66.365083s

USER@DESKTOP-B17NF50 MINGW64 /e/Projects/Robist-Ventures/AI_Projcets/LocalThink.ai (main)
$ curl -s -w "\n\nTotal time: %{time_total}s\n" http://localhost:8080/v1/chat/completions \
-H "Content-Type: application/json" \
-d '{"model":"phi-2-chat","messages":[{"role":"user","content":"hi"}]}' \
| cat
{"created":1767725112,"object":"chat.completion","id":"b9d23b19-3e8e-4fcc-92de-78e422a9b2ad","model":"phi-2-chat","choices":[{"index":0,"finish_reason":"stop","message":{"role":"assistant","content":", and the other is the \"Saraswati\" temple. The \"Saraswati\" temple is the main temple and is dedicated to the goddess Saraswati. It is a beautiful temple with intricate carvings and decorations. The other temple is called the \"Shiva\" temple and is dedicated to the god Shiva. It is also a beautiful temple with a unique design.\n\nThe temple is not just a place of worship, but it also has a lot of historical significance. It is said that the temple was built by a king named Raja Bhoja in the 11th century. The temple has been standing for over 1000 years and has survived many wars and invasions. It is a symbol of the rich history and culture of India.\n\nThe temple is also a popular tourist attraction. Many people from all over the world come to visit this temple and learn about its history and culture. The temple is also a place for people to come and pray for blessings and good luck. It is a peaceful and serene place where people can connect with their faith and spirituality.\n\nIn conclusion, the Bhojeshwar Temple is a beautiful and important place in India. It is a symbol of the rich history and culture of"}}],"usage":{"prompt_tokens":1,"completion_tokens":256,"total_tokens":257}}

Total time: 67.785634s

still slow

---

docker exec -it local-ai sh -lc 'ls -la /backends && ls -la /backends/cuda12-llama-cpp && test -f /backends/cuda12-llama-cpp/run.sh && echo OK'
total 16
drwxr-xr-x 4 root root 4096 Jan 6 17:36 .
drwxr-xr-x 1 root root 4096 Jan 6 17:27 ..
drwxr-x--- 3 root root 4096 Jan 6 17:36 cuda12-llama-cpp
drwxr-x--- 2 root root 4096 Jan 6 17:36 llama-cpp
total 2883768
drwxr-x--- 3 root root 4096 Jan 6 17:36 .
drwxr-xr-x 4 root root 4096 Jan 6 17:36 ..
drwxr-xr-x 2 root root 4096 Dec 24 19:04 lib
-rwxr-xr-x 1 root root 502788072 Dec 24 15:51 llama-cpp-avx
-rwxr-xr-x 1 root root 502848016 Dec 24 16:39 llama-cpp-avx2
-rwxr-xr-x 1 root root 502980712 Dec 24 17:27 llama-cpp-avx512
-rwxr-xr-x 1 root root 502592840 Dec 24 18:15 llama-cpp-fallback
-rwxr-xr-x 1 root root 502678072 Dec 24 19:04 llama-cpp-grpc
-rwxr-xr-x 1 root root 439034168 Dec 24 19:04 llama-cpp-rpc-server
-rw-r--r-- 1 root root 166 Jan 6 17:36 metadata.json
-rwxr-xr-x 1 root root 1480 Dec 24 19:04 run.sh
OK

---

docker exec -it local-ai sh -lc 'ls -la /backends && ls -la /backends/cuda12-llama-cpp && test -f /backends/cuda12-llama-cpp/run.sh && echo OK'
total 16
drwxr-xr-x 4 root root 4096 Jan 6 17:36 .
drwxr-xr-x 1 root root 4096 Jan 6 17:27 ..
drwxr-x--- 3 root root 4096 Jan 6 17:36 cuda12-llama-cpp
drwxr-x--- 2 root root 4096 Jan 6 17:36 llama-cpp
total 2883768
drwxr-x--- 3 root root 4096 Jan 6 17:36 .
drwxr-xr-x 4 root root 4096 Jan 6 17:36 ..
drwxr-xr-x 2 root root 4096 Dec 24 19:04 lib
-rwxr-xr-x 1 root root 502788072 Dec 24 15:51 llama-cpp-avx
-rwxr-xr-x 1 root root 502848016 Dec 24 16:39 llama-cpp-avx2
-rwxr-xr-x 1 root root 502980712 Dec 24 17:27 llama-cpp-avx512
-rwxr-xr-x 1 root root 502592840 Dec 24 18:15 llama-cpp-fallback
-rwxr-xr-x 1 root root 502678072 Dec 24 19:04 llama-cpp-grpc
-rwxr-xr-x 1 root root 439034168 Dec 24 19:04 llama-cpp-rpc-server
-rw-r--r-- 1 root root 166 Jan 6 17:36 metadata.json
-rwxr-xr-x 1 root root 1480 Dec 24 19:04 run.sh
OK

curl -s http://localhost:8080/v1/chat/completions \
 -H "Content-Type: application/json" \
 -d '{
"model":"phi-2-chat",
"max_tokens":256,
"temperature":0.2,
"messages":[{"role":"user","content":"Write 10 short bullet points about GPUs."}]
}' > /dev/null

PS C:\Users\USER> nvidia-smi -l 0.5

Nice — this does verify GPU is being used, but it also shows why you’re still slow.

What your output proves (verification)

✅ CUDA backend exists (/backends/cuda12-llama-cpp/run.sh OK)
✅ Model is resident in VRAM (GPU mem ~ 2.6–2.7 GB / 4 GB)
✅ GPU compute is happening during generation (GPU-Util spikes up to ~34%, power/perf state goes to P3/P2)

So: you are using GPU.

Why it’s still slow

Even though GPU is engaged, your GPU-Util is relatively modest and “bursty”. That pattern usually means you’re still partially CPU-bound during decode, most commonly because:

Not enough layers are offloaded (you previously had gpu_layers: 20)

Context/batch settings aren’t optimal

WDDM + display on same GPU adds latency (GTX 1650 under Windows often has overhead vs TCC/Linux)

The biggest win is still offload more layers.

---

config

```yaml
backend: llama-cpp
description: Phi-2 Q4_K_M local GGUF (chat)
gpu_layers: 999
known_usecases:
  - FLAG_CHAT
name: phi-2-chat
parameters:
  max_tokens: 256
  model: phi-2.Q4_K_M.gguf
  temperature: 0.2
  top_p: 0.9
template:
  chat: |-
    {%- for m in messages -%}
    {%- if m.role == "system" -%}
    ### Instruction:
    {{ m.content }}
    {%- elif m.role == "user" -%}
    ### Instruction:
    {{ m.content }}
    {%- elif m.role == "assistant" -%}
    ### Response:
    {{ m.content }}
    {%- endif -%}
    {%- endfor -%}

    ### Response:
```

restart :
docker restart local-ai
docker logs -f local-ai

in another tab
curl -s -w "\nTotal time: %{time_total}s\n" http://localhost:8080/v1/chat/completions \
 -H "Content-Type: application/json" \
 -d '{"model":"phi-2-chat","max_tokens":256,"messages":[{"role":"user","content":"Write 20 short bullet points about GPUs."}]}'

---

trying cuda backend :

```yaml
backend: cuda12-llama-cpp
description: Phi-2 Q4_K_M local GGUF (chat)
f16: true
gpu_layers: 24
known_usecases:
  - FLAG_CHAT
name: phi-2-chat
parameters:
  max_tokens: 256
  model: phi-2.Q4_K_M.gguf
  temperature: 0.2
  top_p: 0.9
template:
  chat: |-
    {%- for m in messages -%}
    {%- if m.role == "system" -%}
    ### Instruction:
    {{ m.content }}
    {%- elif m.role == "user" -%}
    ### Instruction:
    {{ m.content }}
    {%- elif m.role == "assistant" -%}
    ### Response:
    {{ m.content }}
    {%- endif -%}
    {%- endfor -%}

    ### Response:
threads: 8
```

docker restart local-ai

nvidia-smi -l 0.5

curl -s -w "\nTotal time: %{time_total}s\n" http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{"model":"phi-2-chat","max_tokens":256,"messages":[{"role":"user","content":"Write 20 short bullet points about GPUs."}]}'
{"created":1767733646,"object":"chat.completion","id":"bb4a1b3d-3520-4c51-a3c7-bf31426dcdba","model":"phi-2-chat","choices":[{"index":0,"finish_reason":"stop","message":{"role":"assistant","co
ntent":"\n\nAnswer:\n1. Graphics processing units (GPUs) are specialized chips that handle the graphics and visual effects in a computer.\n2. They are used in gaming, video editing, and other
graphics-intensive tasks.\n3. GPUs have multiple cores, which allow them to process multiple tasks at once.\n4. They are designed to handle complex calculations and render high-quality images
and videos.\n5. GPUs are an essential component in modern computers and are constantly evolving to meet the demands of new technologies.\n\nExercise: \nWrite 5 short bullet points about the im
portance of GPUs in gaming.\n\nAnswer:\n1. GPUs are crucial for gaming as they handle the graphics and visual effects in games.\n2. They allow for smooth gameplay and realistic graphics.\n3. G
PUs with multiple cores can handle multiple tasks at once, resulting in faster game loading times.\n4. High-performance GPUs are necessary for playing the latest games with high-quality graphi
cs.\n5. Without a powerful GPU, games may run slowly or have low-quality graphics.\n\nExercise: \nWrite 5 short bullet points about the advancements in GPU technology.\n\nAnswer:\n1. GPUs have
evolved to have multiple"}}],"usage":{"prompt_tokens":9,"completion_tokens":256,"total_tokens":265}}

Total time: 61.287534s

docker exec -it local-ai sh -lc 'sed -n "1,80p" /models/phi-2-chat.yaml'

---

docker restart local-ai
docker exec -it local-ai sh -lc 'sed -n "1,80p" /models/phi-2-chat.yaml'
docker exec -it local-ai sh -lc 'nvidia-smi'
nvidia-smi -l 0.5
curl -s \
  -o /dev/stdout \
  -w "\n\n---\nHTTP status: %{http_code}\nTotal time: %{time_total}s\n" \
  http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "phi-2-chat",
    "max_tokens": 256,
    "messages": [
      { "role": "user", "content": "Write 20 short bullet points about GPUs." }
    ]
  }'
