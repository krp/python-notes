# Concurrency

`async`/`await` for I/O-bound concurrency. Thread pools for CPU-bound work. Two patterns you'll use in Lambda handlers and CDK tooling.

## async/await basics

`async def` defines a coroutine. `await` suspends until the awaited thing completes. `asyncio.run()` is the entry point.

```python
import asyncio

async def fetch(url: str) -> str:
    print(f"fetching {url}...")
    await asyncio.sleep(0.1)    # simulates network I/O
    return f"<content of {url}>"

async def main():
    result = await fetch("https://api.example.com/videos")
    print(result)

asyncio.run(main())
```

## asyncio.gather — run concurrently

The whole point of async. Multiple I/O operations in parallel without threads.

```python
async def main():
    results = await asyncio.gather(
        fetch("api.example.com/videos"),
        fetch("api.example.com/users"),
        fetch("api.example.com/stats"),
    )
    print(results)  # all three results, roughly in parallel

asyncio.run(main())
```

Elapsed time: max of individual calls, not sum. 100ms for 3 calls vs 300ms sequentially.

## asyncio.to_thread — run blocking code

For libraries without async support (most of boto3). Runs the blocking call in a thread pool.

```python
import time
import asyncio

def blocking_s3_upload(key: str) -> str:
    time.sleep(0.2)   # simulates boto3 S3 upload
    return f"s3://bucket/{key}"

async def main():
    files = ["cat.mp4", "dog.mp4", "bird.mp4"]
    tasks = [asyncio.to_thread(blocking_s3_upload, f) for f in files]
    results = await asyncio.gather(*tasks)
    print(results)

asyncio.run(main())
```

## ThreadPoolExecutor — parallel CPU work

For CPU-bound tasks. Not for I/O — use async for that.

```python
from concurrent.futures import ThreadPoolExecutor

def cpu_heavy(n: int) -> int:
    return sum(i * i for i in range(n))

with ThreadPoolExecutor(max_workers=4) as executor:
    futures = [executor.submit(cpu_heavy, 10_000_000) for _ in range(4)]
    results = [f.result() for f in futures]
```

## Lambda handler pattern

Async handler for parallel API calls:

```python
import asyncio
import boto3

async def fetch_metadata(bucket: str, keys: list[str]) -> list[dict]:
    s3 = boto3.client("s3")
    tasks = [
        asyncio.to_thread(s3.head_object, Bucket=bucket, Key=k)
        for k in keys
    ]
    return await asyncio.gather(*tasks)

def lambda_handler(event, context):
    return asyncio.run(fetch_metadata(
        event["bucket"], event["keys"]
    ))
```

## When to use what

| Scenario | Tool |
|---|---|
| Parallel HTTP / API calls | `asyncio.gather` |
| Blocking boto3 calls | `asyncio.to_thread` |
| CPU-bound computation | `ThreadPoolExecutor` |
| Background periodic tasks | `asyncio.create_task` |
| One-shot async script | `asyncio.run(main())` |
