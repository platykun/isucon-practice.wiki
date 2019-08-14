### 参考サイト

[Go で利用できるプロファイリングツール pprof の読み方 - Qiita](https://qiita.com/ikawaha/items/e3b35f09fb49e9217924)

### ログの出力実装

#### ctrl+Cで停止してしまう場合

```go
cpuprofile := "mycpu.prof"
f, profErr := os.Create(cpuprofile)
*if*profErr != nil {
	log.Fatal(profErr)
}
pprof.StartCPUProfile(f)
*defer*pprof.StopCPUProfile()
c := make(*chan*os.Signal, 1)
signal.Notify(c, os.Interrupt)
*go func*() {
	*for*sig := *range*c {
		log.Printf("captured %v, stopping profiler and exiting...", sig)
		pprof.StopCPUProfile()
		os.Exit(1)
	}
}()
```

#### 通常

```
cpuprofile2 := "mycpu.top.prof"
f, err := os.Create(cpuprofile2)
*if*err != nil {
	log.Fatal(err)
}
pprof.StartCPUProfile(f)
*defer*pprof.StopCPUProfile()
```

グラフィカルにプロファイリング結果を閲覧する
```sh
go tool pprof myprog mycpu.prof
> web
```

出力イメージ

https://github.com/platykun/isucon-practice/blob/master/svg/pprof004.svg