# format_share_jd_code 使用说明
动态获取docker 下 所有账号 `长期活动互助码` 并写入 config 配置

## 更新
2.25 新增 支持 node 环境 同步本地 互助码 到 配置文件

## 使用说明
1. 非常重要！
你需要 在 node 版本中 打开 网页控制台 -首页 - 在线编辑工具中 找到 填写互助码部分
在互助码最前面和最后面 各 添加一行 # format_share_jd_code
例：
```
# format_share_jd_code
################################## 定义东东农场互助（选填） ##################################
xxxx
xxx
# format_share_jd_code
```

3. 添加变量 `export REPLACE_SHARE_CODES="true"`(定义是否需要开启自动替换配置) true自动替换， false不替换

2. diy配置更新(推荐)
    把 脚本 配置进去。。。看 diy.sh 说明 配置好
    可直接使用懒人配置 `https://raw.githubusercontent.com/qq34347476/js_script/master/diy.sh`

   手动更新：
```
    docker exec -it jd /bin/bash
    cd script
    wget https://gitee.com/qq34347476/quantumult-x/raw/master/format_share_jd_code.js
    cd ..
    bash jd format_share_jd_code.js now
```

## format_share_jd_code 详细参考位置
> 可参考下面配置 中的 `【两处 # format_share_jd_code】` 自行修改 配置文件

```sh
 https://gitee.com/qq34347476/quantumult-x/raw/master/sample/config.sh.sample
``` 