Welcome to my SimpleElastix fork wiki!

The intent of this fork is to build [SimpleElastix](https://github.com/kaspermarstal/SimpleElastix) as a [docker container](https://hub.docker.com/r/liviabarazzetti/simpleelastix/), integrated with the [statismo extension](https://github.com/statismo/statismo-elastix) (see also http://zarquon42b.github.io/2015/11/19/SimpleElastix/ ).

In order to overcome the time-out problem on Dockerhub, there are 4 branches:
### SimpleElastix 
original repository
### StatismoConfig
Dockerfile with elastix superbuild (modified to use system HDF5 and ELASTIX_USER_COMPONENT_DIRS)
and statismo build. Only ITK and statismo are compiled 

[Difference with SimpleElastix branch]( https://github.com/livia-b/SimpleElastix/compare/livia-b:SimpleElastix...StatismoConfig) 

### Docker
downloads liviabarazzetti/simpleelastix:ElastixBuild (compiled from SimpleElastix) and start building

