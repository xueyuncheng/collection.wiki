
## 模拟内存占用率 超过90%

```sh
stress-ng --vm-bytes $(awk '/MemAvailable/{printf "%d\n", $2 * 0.9;}' < /proc/meminfo)k --vm-keep -m 1
```

## 模拟cpu占用率 超过90%

```sh
stress-ng -c 0 -l 90
# -c N, --cpu N: 模拟cpu的数量，0为所有
# -l P, --cpu-load P: 模拟每一个cpu的占用率，0为sleep，100为full load
```
参考：https://serverfault.com/questions/796225/stress-ng-simulate-specific-cpu-percentages