{
 "exe": "/home/nonya/project-maya/build-hip/maya-ds4",
 "args": [
  "--pack",
  "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1214-Maya-GGUF/Maya-XS/maya-ds4",
  "--max-context",
  "262144",
  "--tp",
  "2",
  "--reserve-mib",
  "1024",
  "--cpu-threads",
  "12",
  "--parallel",
  "2",
  "--ablate",
  "/home/nonya/Maya-data/models/refusal-directions/DeepSeek-V4.1-Flash-1214-refusal-direction.gguf",
  "--ablate-default",
  "off",
  "--dspark",
  "on"
 ],
 "cwd": "/home/nonya/project-maya",
 "tokenizer": "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1214-Maya-GGUF/Maya-XS/maya-ds4/tokenizer",
 "backend": "hip",
 "model_name": "deepseek-v4.1-flash-1214",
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
 "log": "/home/nonya/project-maya/maya-deepseek-1214-maya-xs-hip.log",
 "installer": {
  "family": "deepseek",
  "models_dir": "/home/nonya/Maya-data/models",
  "quant": "DeepSeek-V4.1-Flash-1214",
  "ds4_quant": "1214-maya-xs",
  "model_dir": "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1214-Maya-GGUF/Maya-XS",
  "written": "2026-12-16 11:09",
  "ablate": "loaded",
  "speed_calibration": {
   "date": "2026-12-16 12:06",
   "version": "1.2.19",
   "dspark_tok_s": 28.47,
   "no_drafting_tok_s": 27.08,
   "drafts_accepted": [
    721,
    883
   ],
   "tokens": [
    1152,
    1152
   ],
   "kept": "dspark",
   "kinds": {
    "chat": [
     25.34,
     20.91
    ],
    "code": [
     27.18,
     29.56
    ],
    "tools": [
     28.97,
     42.13
    ]
   }
  }
 },
 "ablate": {
  "file": "/home/nonya/Maya-data/models/refusal-directions/DeepSeek-V4.1-Flash-1214-refusal-direction.gguf",
  "model": "DeepSeek-V4.1-Flash-1214",
  "fitted_on": "Ref-FP"
 }
}
