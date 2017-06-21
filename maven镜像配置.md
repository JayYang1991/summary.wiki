# Maven使用镜像
  
  这里推荐使用阿里Maven仓库镜像（Nexus仓库），希望能稳定存活。 
  修改Maven的settings.xml文件，配置mirrors的子节点，添加如下mirror：

<mirror>

    <id>nexus-aliyun</id>

    <mirrorOf>*</mirrorOf>

    <name>Nexus aliyun</name>

    <url>http://maven.aliyun.com/nexus/content/groups/public</url>

</mirror> 