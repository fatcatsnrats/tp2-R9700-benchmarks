  muse-glimmer-1.5:
    model: /models/Danielkgr/Muse-Glimmer-1.5-30B-IQ8R.rad
    tp: 2
    tp-wire: exact
    p2p: auto
    max-model-len: 262144
    max-num-seqs: 8
    max-num-batched-tokens: 2048
    kv-cache-dtype: i8
    num-speculative-tokens: 15
    prefix-cache-mib: 4096
    checkpoint-slots: 32
    mm-max-patches: 16384
    temp: 1.0
    top-p: 0.95
    top-k: 64
    reasoning-effort-map: {max: xhigh}
    default-max-tokens: 16384
    max-tokens-cap: 16384
