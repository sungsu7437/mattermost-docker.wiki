solving network error with following command to use network load balancer.
default protocol for classic and application load balancer are http protocol.
network load balancer's default protocol is tcp.

https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/command-options-general.html
![image](https://user-images.githubusercontent.com/10592694/63592347-575a4c00-c5ec-11e9-8aa1-6ca656accfb1.png)


eb create test-nev -i t2.small --elb-type network