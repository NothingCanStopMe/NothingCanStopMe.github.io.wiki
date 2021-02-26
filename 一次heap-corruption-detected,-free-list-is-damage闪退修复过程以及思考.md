### 问题描述
* 年前给运营打ios包的时候, 整个游戏出现了一个异常闪退
* heap corruption detected, free list is damage
* 意思是检测到堆损坏, 空闲列表已损坏. 很奇怪的问题 android上面从未出现过这个闪退, 且每次闪退的位置都不一样
* 一进入主界面可能闪退, 战斗打几把可能闪退, 甚至打开个界面都有可能闪退
* 真机调试时, 出现的闪退断点问题有好多种
* l_alloc 方法的 return realloc(ptr, nsize) 会出现闪退
* FileUtilsApple::getValueMapFromData 会出现闪退
* cocos2d::_createSystemFont 会出现闪退
* 等等一大推地方都会闪退
* 这些闪退的逻辑执行路径, 位置都不相同
* 为此我非常迷惑
### 问题分析
* 一开始我以为是android和ios的某个设置不一样, 导致android和ios表现不一致
* 然后我开启了我的baidu bing csdn github-cocos2dx github-fairygui stack-overflow 搜索之旅
* 经过一天的搜索, 我找到了一条 [xcode10.0疑难问题](https://www.jianshu.com/p/510ea00cfaf0) 描述的内容和我所出现的问题很相似, 我照着上面开启了access Wifi Infomation 之后, 并没有什么用处
* 然后我又找到了一篇 [heap corruption detected错误解决方法调试方法](https://blog.csdn.net/wzm199012/article/details/41551941)
* 又找到了一篇[Solving a Mysterious Heap Corruption Crash](https://topologyeyewear.github.io/engineering-blog/2018/03/07/heap_corruption/)
* 以及后续搜索到的零零碎碎的答案
* 总结出了几个可能导致这个问题的点
1. 拷贝时, 内容超过申请的空间, 比如memcpy的时候, size参数比new出来的空间还大
2. 可能存在内存溢出, 需要检查指针内存的申请情况
3. 可能存在多次释放同一个内存空间的行为
* 针对上面几个点我开始尝试找到发生问题的关键点/切入点
* 同时花了一个下午接入了bugly ios sdk辅助分析问题
### 寻找问题关键点/切入点
* 经过一个下午的不断kill掉应用 打开应用 进入主城 pve战斗几场, 重复开关阵容界面等等操作
* 我发现一个规律登录界面从不会闪退, 进入主城会闪退, 战斗会闪退, 开关阵容界面不会闪退, 重复招募不会闪退
* 我开始断定不是flash(我们用Lua实现了一套flash特效播放）的问题, 可能是lua的逻辑或者cocos2dx底层 fairygui底层 libevent底层的问题
* 从cocos2dx-lua框架开始排除, 我从官网下载了和项目同一个版本的cocos2dx-lua 3.17.2的demo工程
* 编译安装到测试机后, 不断的开光游戏, 使用示例等等操作十数次也没有发现闪退, 排除了cocos2dx-lua框架问题
* 我怀疑是我们的libevent网络底层或者lua逻辑哪里有问题
* 我将游戏的逻辑删除到只剩下登录界面和点了登录之后只弹出主界面(没有背景部分, 没有任何界面逻辑, 单纯的fgui.UIPackage:createObject()创建i出来后addchild到登录界面上), 重复开关应用几次之后还是会闪退
* 这个时候我就抓狂了, 一个纯UI都能闪退, 为什么登录界面不会闪退....生无可恋
* 这个时候我想起会不会是fairygui的某个组件导致的呢, 我将主城界面的组件一个一个删除, 最后删除了txtRank(bmf美术字组件)之后, 游戏突然不会闪退了, 总算是找到了一个可能的点了
* 这个时候我果断将 FUILabel.cpp 的 applyTextFormat方法内的
```
        if (_fontName.find("ui://") != -1)
        {
            setBMFontFilePath(_fontName);
        }
        else
        {
            bool ttf = false;
            const std::string& fontName = UIConfig::getRealFontName(_fontName, &ttf);
            if (ttf)
            {
                _fontConfig.fontFilePath = fontName;
                _fontConfig.fontSize = _textFormat->fontSize;
                setTTFConfig(_fontConfig);
            }
            else
            {
                setSystemFontName(fontName);
            }

            if (oldType == LabelType::BMFONT)
                setTextColor((Color4B)_textFormat->color);
        }
```
注释为:
``` 
        // if (_fontName.find("ui://") != -1)
        // {
        //     setBMFontFilePath(_fontName);
        // }
        // else
        // {
            bool ttf = false;
            const std::string& fontName = UIConfig::getRealFontName(_fontName, &ttf);
            if (ttf)
            {
                _fontConfig.fontFilePath = fontName;
                _fontConfig.fontSize = _textFormat->fontSize;
                setTTFConfig(_fontConfig);
            }
            else
            {
                setSystemFontName(fontName);
            }

            if (oldType == LabelType::BMFONT)
                setTextColor((Color4B)_textFormat->color);
        // }
```
* 惊喜的发现整个游戏都不会闪退了, 当时就惊了
* 切入点找到了, 就是由于bmfont(美术字的问题导致游戏闪退)
### 分析切入点以及找到具体的闪退原因
* 我第一反应是不是fairygui将所有UI用到的bmfont字体全部打包成了一张图导致生成的时候texture2D的数据越界了
* 我将游戏UI用到的bmfont全部分散成一个bmfont一个package, 但是游戏还是会闪退
* 这个时候我断定, 肯定是fairygui关于bmfont这块的源码有问题
* 经过一番分析源码, 我估计是UIPackage.cpp 的 loadFont方法解析bmfont图片数据的时候出问题了
* 但是逐行看了半小时, 感觉上没啥问题
* 直到我看到了最后两行
``` 
delete buffer;
item->setItemRawData(nullptr);
```
* 刚好电脑右边的窗口在查看UIPackageItem::getItemRawData()打开了UIPackageItem.cpp文件, 里面setItemRawData这样子的
```
        if (val != rawData)
	{
		CC_SAFE_RELEASE(rawData);
		rawData = val;
		CC_SAFE_RETAIN(rawData);
	}
```
* 这不刚好符合多次释放同一块内存的理论, 会导致这个问题出现吗, 因为buffer是这么赋值的
```
void UIPackage::loadFont(PackageItem* item)
{
    ...
    ByteBuffer* buffer = item->getItemRawData();
    ...
    delete buffer;
    item->setItemRawData(nullptr);
}
```
* delete buffer; CC_SAFE_RELEASE(rawData);都是释放同一块内存空间
### 问题修复
* 我不管delete buffer; 这行注释了会不会闪退先注释了试试
* 按照之前的重现流程跑了将近一个小时的游戏, 没闪退了, 终于解决了这个问题
* 然后仔细分析逻辑发现这个delete buffer; 可有可无, 直接= nullptr;即可
```
    buffer = nullptr;
    item->setItemRawData(nullptr);
```
* 查找整个fairygui是否还有此类操作, 全部按照这个逻辑修复, 完成了整个问题的修复
* 花了整整六天时间的问题终于被我修复了

### 事后总结与经验分析
* 问题总出现于一点点小的疏忽, 基础认知于代码规范是多么的重要啊!!! 事前不规范, 事后两行泪
* 并且梳理了一下查类似问题的流程
1. 广搜索, 看看网上有没有类似的问题, 有没有类似的解决方案, 如果没有就看看这个问题的产生规律是什么
2. 找到必现点或必现流程, 就是一步一步删掉其他逻辑, 直到找到某一块逻辑一定会导致这个问题为止
3. 大胆脑洞, 脑洞之后大胆打印关键信息或者注释掉多余的逻辑
4. 最后总会找到某一段代码可能符合为什么导致这个问题的规律
5. 修改完毕之后检查有没有类似的用法
6. 最后将所有东西记录下来, 给自己或别人借鉴或警醒
* 终起原理是ios使用的紧张内存管理策略, free掉之后就可能立刻被别人使用
* android使用的是宽松内存管理策略, free掉之后还要等待gc, gc完之后还有内存碎片等一大堆操作才有可能被别人使用
* 参考 [ios内存管理和malloc源码解析](https://developer.aliyun.com/article/3065)
* 参考 [android内存分配与回收](https://blog.csdn.net/xiangzhihong8/article/details/52176619)

### 感谢
* 在这里感谢各位同事的帮忙, 特别是一组和楼下的ios技术支持
