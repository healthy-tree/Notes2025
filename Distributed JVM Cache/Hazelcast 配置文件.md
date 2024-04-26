Hazelcast 配置文件

```yaml
hazelcast:
  split-brain-protection:
    default:
      member-count-split-brain-protection: 3

  serialization:
    enable-compression: true

  cluster-name: hazelcast-cluster-cnap
  network:
    failure-detector:
      icmp:
        enabled: false
        max-attempts: 5
        ttl: 255
    join:
      multicast:
        enabled: true
      auto-detection:
        enabled: false
      tcp-ip:
        enabled: false
        member-list:
          #          - localhost:5799
          - 192.168.56.1
          - 192.168.56.1-2
  cp-subsystem:
    cp-member-count: 3
  flake-id-generator:
    default:
      prefetch-count: 120
      prefetch-validity-millis: 600000
      epoch-start: 1514764800000
      node-id-offset: 0
      bits-sequence: 6
      bits-node-id: 16
      allowed-future-millis: 15000
      statistics-enabled: true
  topic:
    default:
      multi-threading-enabled: true
  map:
    default:
      in-memory-format: BINARY
      metadata-policy: CREATE_ON_UPDATE
      statistics-enabled: true
      per-entry-stats-enabled: true
      cache-deserialized-values: ALWAYS
      backup-count: 1
      async-backup-count: 0
      time-to-live-seconds: 60
      max-idle-seconds: 60
      eviction:
        eviction-policy: LRU
        max-size-policy: PER_NODE
      near-cache:
        time-to-live-seconds: 30
        max-idle-seconds: 50
        invalidate-on-change: true
        in-memory-format: BINARY
        cache-local-entries: true
        eviction:
          size: 1000
          max-size-policy: ENTRY_COUNT
          eviction-policy: LFU
  pn-counter:
    default:
      replica-count: 10
      statistics-enabled: true
  ringbuffer:
    rb1:
      capacity: 900
  queue:
    default:
      max-size: 0
      backup-count: 1
      async-backup-count: 0
      empty-queue-ttl: -1
      statistics-enabled: true
#      queue-store:
#        class-name: com.hazelcast.QueueStoreImpl
#        properties:
#          binary: false
#          memory-limit: 1000
#          bulk-load: 500
      split-brain-protection-ref: queue-splitbrainprotection-name
      priority-comparator-class-name: com.example.demo.control.PQComparator
```