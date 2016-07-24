Welcome to the WBSBlog wiki!

# WBSBlog

WBSBlog是著名开源内容管理系统Wordpress的移动iOS版（非官方），目前仅支持Wordpress，后续将开放支Zblog

WBSBlog is an open source *Wordpress* client for iOS, released under the Apache License V2. The author stole the idea from [Terwer](https://github.com/terwer) ’s [OneBlogiOS](https://github.com/terwer/OneblogiOS) , so that people can make crappy clones.

## 项目状况
目前项目基础XMLPRC接口开发，对于JsonApI的接口开发因为目前国内对于WP—REST—API的文档和资料太少，并且仅有的一些资料也都是混混沌沌，简单的翻译一下JSON—API的文档说明而已，并没有找到有过这方面长期开发或者关注的开发者，所以目前的项目的开发计划是：
1.修改UI
2.翻译REST—API官方文档
3.参考学习Wordpress社区官方的Wordpress-Api

所以在这里，如果有看到这个项目并且对于REST-API（JSON）开发文档翻译和学习有兴趣的伙伴，欢迎加入，请直接站内[issues](https://github.com/webersongao/WBSBlog/issues)我

## 目录简介
* API ——— 包含API和API返回数据的封装模型
* Utils、Lib ——— 常用的工具方法、类扩展及第三方库
* home、tag、publish...... ——— 各个具体界面
* WBSRootTabBarController WBSBaseViewControllers ——— 主要的视图控制器（作为基类或使用较广的控制器）


演示
---
1、博客首页

![](https://github.com/webersongao/WBSBlog/blob/master/OtherResource/1.png)

2、导航

![](https://github.com/webersongao/WBSBlog/blob/master/OtherResource/3.png)

3、发布

![](https://github.com/webersongao/WBSBlog/blob/master/OtherResource/3.png)

4、设置

![](https://github.com/webersongao/WBSBlog/blob/master/OtherResource/4.png)

## 运行项目
1. 下载zip文件
2. 打开project即可


## 项目用到的开源类库、组件

序号 | 类库名称 | 说明
------------- | ------------- | -------------
1             | AFNetworking  | 网络请求
2            | TGMetaWeblogApi | MetaWeblogApi https://github.com/terwer/TGMetaWeblogApi
3            | SDFeedParser | Wordpress JSON API https://github.com/terwer/SDFeedParser
4             | RESideMenu       | 侧拉栏
5             | MBProgressHUD    | 显示提示或加载进度
6             | SDWebImage       | 加载网络图片和缓存图片
7             | TTTAttributedLabel | 支持富文本显示的label
8             | GPUImage         | 实现模糊效果
9             | Mansory | 自动布局框架
10            | FontAwesome      | 图标字体（ http://fortawesome.github.io/Font-Awesome/icons/ ）
11            | MZDayPicker      | 日期
12            | ToMarkdown       | 解析文章为markdown
13            | GHMarkdownParser  |解析文章为HTML

## 开源协议

Oneblog app is under the Apache License V2. See [the LICENSE file](https://github.com/terwer/OneblogiOS/blob/master/LICENSE.md) for more details.