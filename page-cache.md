# page cache

* Linux Kernel의 **Page Cache**는 DISK I/O 성능을 향상시키기 위하여 한번 읽어들인 파일의 내용을 커널 메모리의 page cache에 저장한다.  

* 이후 AP의 I/O 연산은 page cache에 대하여 이뤄진다. 즉, 메모리를 통해 읽고 쓸 수 있다.  
* **write-back** 정책 : 캐시에 변동사항을 저장한 후 evict 등의 이후 시점에 실제 디스크에 dirty된 페이지를 쓴다.  



![image](https://user-images.githubusercontent.com/62331555/81669624-70a86e80-9481-11ea-8183-0e578c3b57f9.png)  
  



[참고1](https://pt.slideshare.net/raghusiddarth/memory-management-in-linux-11551521)  
[참고2](https://brunch.co.kr/@alden/25)  
