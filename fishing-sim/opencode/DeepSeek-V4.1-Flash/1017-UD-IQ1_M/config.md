{
 "exe": "/home/nonya/project-maya/build-hip/maya-ds4",
 "args": [
  "--pack",
  "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1017-GGUF/UD-IQ1_M/maya-ds4",
  "--max-context",
  "262144",
  "--tp",
  "2",
  "--dspark",
  "none",
  "--reserve-mib",
  "1024",
  "--cpu-threads",
  "12",
  "--parallel",
  "2",
  "--prefill-chunk",
  "8192",
  "--ablate",
  "/home/nonya/Maya-data/models/refusal-directions/DeepSeek-V4.1-Flash-refusal-direction.gguf",
  "--ablate-default",
  "off"
 ],
 "cwd": "/home/nonya/project-maya",
 "tokenizer": "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1017-GGUF/UD-IQ1_M/maya-ds4/tokenizer",
 "backend": "hip",
 "model_name": "deepseek-v4.1-flash",
 "gpu": [
  0,
  1
 ],
 "sampling": {
  "temperature": 1.0,
  "top_p": 1.0
 },
 "reasoning_effort": "high",
 "lib_dirs": [
  "/opt/rocm/lib"
 ],
 "port": xxxx,
 "env": {
  "DS4_INDEX_TC_GFX12": "1",
  "MAYA_VRAM_RESERVE_SETUP_MB": "3072",
  "MAYA_DS4_HIP_PEER_AR": "auto",
  "MAYA_DS4_TP_GGUF_UNEVEN": "1",
  "MAYA_DS4_AR2_DECODE": "1"
 },
 "host": "xxxx",
 "log": "/home/nonya/project-maya/maya-ds4-hip.log",
 "installer": {
  "family": "deepseek",
  "models_dir": "/home/nonya/Maya-data/models",
  "quant": "DeepSeek-V4.1-Flash-1017",
  "ds4_quant": "gguf-iq1_m",
  "model_dir": "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1017-GGUF/UD-IQ1_M",
  "written": "2026-12-10 18:20",
  "ablate": "loaded",
  "as_set_up": {
   "context": 262144,
   "gpus": [
    0,
    1
   ],
   "env": {
    "MAYA_VRAM_RESERVE_SETUP_MB": "3072"
   },
   "ablate": false,
   "images": true,
   "reserve_mib": 3072,
   "parallel": 2,
   "draft": "none",
   "tp": 2,
   "mmap": "auto",
   "prefill_chunk": 8192,
   "cpu_threads": 12,
   "prompt_lookup": true,
   "dspark_conf": null,
   "fast_prefill": false
  },
  "calibration": {
   "date": "2026-12-11 10:39",
   "own": {
    "--tp": 2,
    "--cpu-threads": 8
   },
   "tp_sweep": {
    "2": {
     "decode": [
      24.3,
      23.2
     ],
     "prompt": 1120
    }
   },
   "thread_sweep": {
    "6": [
     21.9,
     21.0
    ]
   },
   "tp_groups": {
    "2": [
     2,
     2
    ]
   },
   "tp_skipped": {},
   "effective_tp": [
    2,
    2
   ],
   "confirm": {},
   "failed": {},
   "tok_s": 23.8,
   "own_tok_s": 23.8,
   "prompt_tok_s": 1120,
   "long_prompt_tokens": 16071,
   "seconds": 331
  }
 },
 "ablate": {
  "file": "/home/nonya/Maya-data/models/refusal-directions/DeepSeek-V4.1-Flash-refusal-direction.gguf",
  "model": "DeepSeek-V4.1-Flash",
  "fitted_on": "Maya-S"
 }
}
