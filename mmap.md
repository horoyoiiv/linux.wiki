
# mmap  
* memory mapped io  
## 1. Read File From DISK using "read()"  
```c
#define BUF_SIZE 1024
 
int main(){
        char buf[BUF_SIZE];
        int fd=open("file.txt",O_CREAT|O_RDWR|O_TRUNC);

        int n=read(fd, buf, BUF_SIZE); // fd에서 BUF_SIZE 이하로 읽어서, buf에 저장한다.
        // 해당 read가 반환되는 시점은 커널 메모리의 page cache에서 데이터가 복사되어, 유저 메모리의 buf에 저장된 후이다. 
        ...
}
```
![image](https://user-images.githubusercontent.com/62331555/81672218-c9c5d180-9484-11ea-8274-e3d035a1ce75.png)  


## 2. Read File From DISK using "mmap()"  
* Disk에서 읽어온 데이터를 커널의 **page cache**에 저장한 후 AP의 **Page Table Entry**가 직접적으로 그곳을 가리키게 함으로써,  
"user buffer에 대한 복사 과정 없이", memory를 읽고 쓰듯 파일을 조작할 수 있는 방법.  



![image](https://user-images.githubusercontent.com/62331555/81672605-56708f80-9485-11ea-9391-891cb23bbc31.png)  















