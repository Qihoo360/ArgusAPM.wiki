## ArgusAPM性能监控平台 ##

ArgusAPM性能监控平台包含了云规则平台（ArgusAPM配置文件）、客户端部分（ArgusAPM SDK）、上传服务器、大数据分析、DC平台页面展示等几个部分。

## 开源部分介绍 ##

本开源项目是客户端部分（ArgusAPM SDK），涉及APP编译阶段和开发阶段，是整个ArgusAPM性能监控平台的核心部分。ArgusAPM SDK包含了APP静态编译阶段的代码织入（AOP织入），APP运行期的性能数据采集、上传等核心逻辑。

## DC平台介绍 ##

[DC平台](https://dc.360.cn/)是ArgusAPM性能数据的web端展示平台，提供了性能数据的分析结果的展示，用于可视化查找APP性能问题。