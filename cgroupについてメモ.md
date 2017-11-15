## cgconfig.confについて
基本的な記述方法
```
group memory_ctl {
      perm {
      	   task {
	   	uid = general;
		gid = general;
	   }
	   admin {
	        uid = general;
		gid = general;
	   }
      }
      memory {

      }
}
```
これだと```/sys/fs/cgroup/memory/memory_ctl```にできる

---
## その他メモ
- 同じプロセスは複数のcgroupには属せないっぽい？
- どうやら一つのcgroupは複数のディレクトリ階層に属することは出来ないっぽい  
