MyBatis Generator生成代码小工具，Mybatis的代码生成器，集成了通用Mapper

简单介绍下项目结构：

BaseEntity：生成的实体类可继承父类，此BaseEntity中可写入公共字段，如：id(主键),updateBy(修改人)updateTime(修改时间)，该类应与实际项目中用的BaseEntity保持数据一致。

MyMapper：自定义Mapper接口,可自定义公共SQL处理方法，该接口也可继承公共SQL处理类，由于我的项目中集成了通用mapper，所以此处与项目中保持一致。

application.properties：生成实体配置信息的文件，源码中有注释。

mybatis-generator.xml：官方要求应有的配置文件，此文件中需要设置的信息已提取到application.properties文件中统一配置。

my-generator-1.0.0.jar：如若BaseEntity、MyMapper有修改，需要重新打包，使自动生成的文件信息准确。

        项目比较简单，随使随用，简单配置后即可使用，可根据项目路径生成文件，也可根绝绝对路径生成文件，可根绝数据库表生成对应三种类型文件，如下：

生成Model类(如：xxx.java)
生成Dao类(如：xxxMapper.java)
生成映射文件(如：xxxMapper.xml)
先介绍到这里，有问题欢迎留言。

源码下载地址：

https://github.com/IsITMan/my-generator.git

欢迎star、欢迎评论。

参考文章：

http://mbg.cndocs.ml/

https://blog.csdn.net/isea533/article/details/42102297