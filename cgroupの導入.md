## 参考
[cgroupsを利用したリソースコントロール入門](https://oss.sios.com/yorozu-blog/cgroups-20150708)  

### ダウンロード
```
$ sudo yum install libcgroup libcgroup-tools
```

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

## cgrules.confについて
```
# /etc/cgrules.conf
#The format of this file is described in cgrules.conf(5)
#manual page.
#
# Example:
#<user>		<controllers>	<destination>
#@student	cpu,memory	usergroup/student/
#peter		cpu		test1/
#%		memory		test2/
general:memory_wl.sh    memory 		test_control/
#general:bash	cpu		cpu_ctl/
general:bash 	memory		memory_ctl/
#general:java	cpu		testcg/
# End of file
```
これだと```/path/to/memory_wl.sh```でmemory_ctlに入らずtest_controlに突っ込める  
memory_wl.shの子プロセスがまとめてmemory_ctlに入るっぽい
