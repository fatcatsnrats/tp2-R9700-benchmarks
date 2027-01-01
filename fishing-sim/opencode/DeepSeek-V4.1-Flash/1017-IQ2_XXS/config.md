{
 "exe": "/home/nonya/project-maya/build-hip/maya-ds4",
 "args": [
  "--pack",
  "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1017-GGUF/IQ2_XXS-Coder/IQ2_XXS/maya-ds4",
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
  "off",
  "--experts",
  "5"
 ],
 "cwd": "/home/nonya/project-maya",
 "tokenizer": "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1017-GGUF/IQ2_XXS-Coder/IQ2_XXS/maya-ds4/tokenizer",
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
  "MAYA_DS4_AR2_DECODE": "1",
  "MAYA_DS4_HC_FUSE": "2",
  "MAYA_DS4_HC_MSN": "1",
  "MAYA_DS4_ROUTE_FUSE": "2",
  "DS4_ROUTE_WARP": "1",
  "DS4_PUB_FOLD": "1",
  "MAYA_DS4_KV_ONE": "1",
  "MAYA_DS4_FIN_FOLD": "1",
  "MAYA_DS4_AR_POST": "1",
  "MAYA_DS4_HOST_FREE_TP": "1",
  "DS4_ROUTER_ROWS": "2",
  "MAYA_DS4_DECODE_TRIM": "7",
  "MAYA_DS4_PROMPT_SKIP": "2",
  "MAYA_DS4_SLOT_KEEP": "1"
 },
 "host": "xxxx",
 "log": "/home/nonya/project-maya/maya-ds4-coder-hip.log",
 "installer": {
  "family": "deepseek",
  "models_dir": "/home/nonya/Maya-data/models",
  "quant": "DeepSeek-V4.1-Flash-1017",
  "ds4_quant": "gguf-iq2_xxs-coder",
  "model_dir": "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1017-GGUF/IQ2_XXS-Coder/IQ2_XXS",
  "written": "2026-12-13 18:31",
  "ablate": "loaded",
  "engram": {
   "source": "DeepSeek-V4.1-Flash-1017-Maya-XS",
   "table_type": "IQ4_NL",
   "folder": "/home/nonya/Maya-data/models/DeepSeek-V4.1-Flash-1017-GGUF/Engram-IQ4_NL"
  },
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
  }
 },
 "ablate": {
  "file": "/home/nonya/Maya-data/models/refusal-directions/DeepSeek-V4.1-Flash-refusal-direction.gguf",
  "model": "DeepSeek-V4.1-Flash",
  "fitted_on": "Maya-S"
 }
}
