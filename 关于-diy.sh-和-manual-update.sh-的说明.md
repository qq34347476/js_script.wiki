推荐 使用 正常情况，我会整理 市面上 除了lxk大佬以外的脚本到 diy.sh 维护更新
第一次使用，复制 diy.sh 到你的配置， 这套diy.sh 会同步 我这个仓库的  diy.sh 和 manual-update.sh

manual-update.sh 是自用的一套 根据所有脚本生成  run-all.sh  一键启动, 使用方法为  docker exec -jd /bin/bash  =>  bash manual-update.sh now
run-all.sh 会默认 剔除： 京东家庭号任务； 京喜 农场、工厂；删除优惠券任务；crazyJoy挂机 可自行  cat run-all  查看