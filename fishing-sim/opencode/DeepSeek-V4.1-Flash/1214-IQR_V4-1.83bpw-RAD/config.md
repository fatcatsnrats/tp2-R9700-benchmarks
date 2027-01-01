server:
  kernels: libr4d,spechub,libavx,libgeneric,libref
memory:
  gpu-memory-mib: 32256
  host-mib: 98304          # pin budget; lower this (not host-pool-mib) on smaller RAM hosts
models:
  deepseek-v4.1-flash:
    aliases: [deepseek41, deepseek-v4.1-flash-1214]
    preload: true
    model: /home/nonya/models-radiance/Pearcenator/deepseek-v4.1-flash-1214-tp4-phaseb-b5-mxfp4.rad
    override-chat-template: /home/nonya/models-radiance/Pearcenator/conf/deepseek41-1214-minja.jinja
    tp: 2
    tp-wire: exact
    placement: expert_tiered
    place-shadow-slots: 4
    place-turnover-floor: 4
    expert-fast-adapt: true
    expert-early-promote: true
    draft-expert-placement: auto
    embedding-placement: ram
    vision-tower-placement: ram     # read once per image; saves 926 MiB VRAM/card
    ngram-placement: disk
    host-pool-mib: 87040   # non-VRAM routed experts across all ranks
    weights-disk-tier: false        # refuses boot instead of silently spilling experts onto NVMe
    expert-profile: /home/nonya/models-radiance/Pearcenator/conf/ds41-1214-live-expert-profile-43l.json
    expert-pin-top: 0.0245
    max-model-len: 524288
    max-num-seqs: 2
    max-num-batched-tokens: 4096
    busy-prefill-chunk: 4096
    checkpoint-interval: 65536
    checkpoint-policy: tip-only
    checkpoint-draft-window: true
    #prefill-span: 4
    #prefill-staging: "off"
    #prefill-span-min: 0
    #prefill-span-first: on
    #prefill-span-pass: step
    #prefix-cache-mib: 0
    #prefix-cache-ttl: 0
    #prefix-resume: nearest
    prefill-span: 1
    prefill-staging: "off"
    prefix-cache-mib: 0
    prefix-cache-ttl: 0
    prefix-resume: nearest
    kv-cache-dtype: fp8
    num-speculative-tokens: 5
    draft-coupling: on
    draft-verify: traversal
    draft-hybrid: "off"
    draft-confidence: /home/nonya/models-radiance/Pearcenator/conf/dspark-conf.bin
    draft-max-lanes: 2
    temp: 1.0
    top-p: 0.95
    top-k: 20
    reasoning-effort-map: "minimal=20,low=35,medium=55,high=75,xhigh=100,max=100"
