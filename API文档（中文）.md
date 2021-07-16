下文中，“软件”指VOICEROID2或A.I.VOICE。

## TtsControl

### 方法

#### public string[] GetAvailableHostNames()
获取所有已安装的软件产品，后续用于`Initialize`。

返回值: `VOICEROID2 (x64)` `VOICEROID2` `A.I.VOICE`中的零到多个。

#### public void Initialize(string serviceName)
初始化，在调用下面的任何方法之前必须已调用过此方法。

serviceName: `VOICEROID2 (x64)` `VOICEROID2` `A.I.VOICE`其中之一。

* 目前本补丁未在`VOICEROID2`（32位）上测试过。

#### public void StartHost()
启动软件 (x64或x86版本，取决于你在`Initialize`时指定的`serviceName`)。

* 对于`A.I.VOICE`，此功能暂不能生效，请自行启动。

#### public void TerminateHost()
关闭你通过`StartHost`启动的软件。

#### public void Connect()
连接到已启动的软件实例 (x64或x86版本，取决于你在`Initialize`时指定的`serviceName`)。

#### public void Disconnect()
断开与软件实例的连接，随后你可以再次`Connect`。

#### public long GetPlayTime()
估计当前文本框中的（已选中）文本的阅读时间。

返回值: 预计时间（毫秒）。

#### public void Play()
合成并播放当前文本框中的（已选中）文本。

当状态为Busy时无法使用此方法。

#### public void Stop()
停止当前正在进行的播放。

当状态为Busy时无法使用此方法。

“播放中”并不是Busy状态，但“合成中”是Busy状态。

#### public void WriteWaveToFile(string path)
输出WAV音频文件。

如果软件已经设置了“输出台词文本”，则文本也会输出为同一目录下的txt文件。

当状态为Busy时无法使用此方法。

path: 保存路径，应当以.wav结尾。

#### public void ReloadVoicePresets()
重新加载语音预设。如果你手动设置了某个声源的情感参数，然后想要继续使用API，你可以通过此方法来刷新语音预设。

#### public void ReloadPhraseDictionary()
重新加载短语词典。

#### public void ReloadSymbolDictionary()
重新加载符号词典。

#### public void ReloadWordDictionary()
重新加载单词词典。

### 属性

#### public HostStatus Status {get;}
获取当前软件实例的状态。

返回值: `HostStatus`，可能的取值为`NotRunning`（未在运行） `NotConnected`（已运行但未连接） `Idle`（空闲） `Busy`（忙碌）。
* 当处于`Busy` `NotRunning` `NotConnected`状态时，许多API不可调用，否则抛出异常。

#### public bool IsInitialized {get;}
如果你已成功调用`Initialize`，则返回true；否则返回false。

#### public string Text {get; set;}
获取/设置文本框中的文本。

#### public int TextPosition {get; set;}
获取/设置当前文本框中的光标位置。

#### public int TextLength {get; set;}
获取/设置当前文本框中的待读文本的长度。

如果设置此值为N，意味着下次`Play`只会阅读当前光标位置后的N个字符。若未`set`设置此值，则`get`的返回值是光标位置到结尾的文本长度。

#### public string Version {get;}
获取软件版本，如`2.1.1.0`。

#### public string[] VoiceNames {get;}
获取所有的声源名称，如`結月ゆかり`。

#### public string[] VoicePresetNames {get;}
获取所有的声源预设名称，这包括声源名称和你自定义的声源预设名称，如`結月ゆかり`, `紲星あかり - 新規`, `琴葉 茜 - コピー`

#### public string CurrentVoicePresetName {get; set;}
获取/设置当前正在使用的声源预设名称，如`結月ゆかり`。当设置时，立即切换声源，因此当状态为Busy时无法调用`set`方法。

#### public MasterControl MasterControl {get; set;}
获取/设置主控状态`MasterControl`，内含`Speed`（语速）`Volume`（音量）等参数。

不能使用`ttsControl.MasterControl.Volume = 1.1;`这种形式来设置值，正确的设置方式是：

``` C#
var control = ttsControl.MasterControl;
control.Volume = 1.1;
tts.MasterControl = control;
```

## MasterControl

### 属性

#### public int LongPause {get; set;}
获取/设置长暂停时间（毫秒）。默认值为370。

#### public double Pitch {get; set;}
获取/设置音高。默认值为1。

#### public double PitchRange {get; set;}
获取/设置语调（抑扬参数）。值越大，高低音变化越明显，反之则不明显（像机器人）。默认值为1。

#### public int SentencePause {get; set;}
获取/设置句间暂停时间（毫秒）。默认值为800。

#### public int ShortPause {get; set;}
获取/设置短暂停时间（毫秒）。默认值为150。

#### public double Speed {get; set;}
获取/设置语速。默认值为1。

#### public double Volume {get; set;}
获取/设置音量。默认值为1。