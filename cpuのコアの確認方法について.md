## 物理CPUの数
```
$ grep physical.id /proc/cpuinfo | sort -u | wc -l
2
```
## CPUごとのコア数
```
$ grep cpu.cores /proc/cpuinfo | sort -u
cpu cores :4
```
## 論理プロセッサの数
```
$ grep processor /proc/cpuinfo | wc -l
16
```