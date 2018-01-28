Welcome to the caffe_test wiki!
# caffe 的两种C++调用方式  
## 自己编写CMaklist.txt  
* 对于caffe的层构造不变，或者只做数据变换或者预测，不作train和test的话可以直接编写CMakelist.txt来写，**具体写法见仓库caffe_test/mnist/predict/CMakeLists.txt**
* 运用时，建一个**bulid**文件夹，在里面执行1.**cmake ..** 2.**make**3.**make install** 
* 如何调用见**caffe_test/mnist/predict/predict.sh**脚本文件
## 重新编译caffe
* 当对于修改比较多的：比如卷积层、池化层修改多的，如果采用上面的方法则自己写cmake很艰难  
* 可以采用将自己的定义的层的cpp或者配置文件去 **加入或替换** caffe相应的路径中 
* 编译时，在顶层目录的bulid的文件夹下,执行1.**cmake ..** 2.**make**3.**make install** 
## 具体如何调用训练可以见caffe_test/mnist/中的的脚本，并且参考给出的链接