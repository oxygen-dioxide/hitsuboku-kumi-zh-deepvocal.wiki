## 仓库目录结构
|目录/文件|功能|
|-|-|
|wav|音频文件|
|models|存放DVModel文件|
|bin|存放打包的音源|
|kumi.dvtb|deepvocal toolbox工程文件|
|kumi.dvmtp|deepvocal mark tool工程文件|
|license.md|用户协议|

## updatemodel.py
这个脚本用来在修改过原音设定之后删除对应的DVModel文件。

具体原理：如果DVModel文件的修改时间比对应的原音设定的修改时间早，则删除该DVModel文件。

使用场景：你发现音源有几个bug，就修改对应的原音设定，把bug修复了。但是，models文件夹中对应的DVModel文件还是原来的版本，需要重新编译。你不想一个个手动输入重新编译的音素名称，就使用updatemodel.py批量删除这些DVModel文件。