## Sound Card 使用 [step]

### MIC 使用
* 录制音频

```bash
$ arecord -l		

# 选择声卡并录制音频
$ arecord -f cd -Dhw:0,0 -d 10 -c 8 /tmp/test.wav
```

<Callout title="提示" type="info">

可通过 `arecord -l` 查看所有可用的 MIC 设备。

</Callout>

PC 使用 ADB 工具拷贝录音音频到电脑进行播放验证

```bash
adb pull /tmp/test.wav ./
```
