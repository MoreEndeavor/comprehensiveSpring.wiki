Welcome to the comprehensiveSpring wiki!

若创建的是非maven项目，而是普通的Java Enterprise项目，这种情况下若想要使用ClassPathResource类加载applicationContext.xml文件，可以把该文件放到src目录下（但不是Java包目录下），否则会报错：

`class path resource [applicationContext.xml] cannot be opened because it does not exist`

