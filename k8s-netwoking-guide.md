# https://morioh.com/p/ecb38c8342ba
간단 요약

## part 1

### Kubernetes Networking Model

- 모든 Pod은 고유의 IP를 가진다.
- Pod IP는 Pod 내부의 모든 컨테이너와 공유한다. 그리고 모든 다른 Pod들과 routable 하다.
- k8s노드에서 구동되는 어떤 정지 컨테이너들은("pause" containers) sandbox 컨테이너라 부르고, 유일한 job은 network namespace (netns, pod내부의 모든 컨테이너들에게 공유됨)를 보존하고 유지하는 역할이다. 
( https://www.ianlewis.org/en/almighty-pause-container )
- pod IP는 컨테이너가 죽거나 새로운 컨테이너로 대체된다고 해도 변하지 않는다.
- IP-per-pod 모델의 큰 장점은 호스트 내에서 ip/port 충돌이 절대 발생하지 않으며, 어플리케이션이 어떤 포트를 사용하는지 염려할 일이 없다는 것이다.
- k8s의 유일한 요구사항은 Pod IP들이 다른 모든 pod들에게 어떤 노드들이든 routable/accessible 한지 여부이다.

### Intra-node communication

- k8s node root network namespace

![k8s-node](https://cdn-images-1.medium.com/max/600/1*h9gyGWgVah4-Rt3SyUBN6w.png)

root netns에 `eth0` 네트워크 인터페이스가 존재

- pods

![each-pod](https://cdn-images-1.medium.com/max/600/1*4Dr6i0cIhQ3YtN7Y3v15Ng.png)

비슷하게, 각 pod는 netns가 있고, vitual 이더넷 pair 연결이 root netns에 연결되어 있다. 기본 pipe-pair. root netns - pod netns

pod는 `eth0` 네트워크 인터페이스를 가지며, pod는 호스트에 대해서 알지 못하고, 자신의 root network setup만 있는 것으로 인지한다. 다른 end 인터페이스는 `vethxxx` 이다.

`ifconfig` 또는 `ip a` 로 당신의 노드에 있는 모든 네트워크 인터페이스 목록을 확인할 수 있다.

![](https://cdn-images-1.medium.com/max/600/1*O8TZAvh7_4Zb7KGoC5JHUA.png)

노드의 모든 pod가 서로 통신하기 위해서 리눅스 이더넷 브릿지인 `cbr0`이 사용된다. 
docker도 유사하게 `docker0`으로 이름을 지었다.
브릿지 리스트를 확인하려면 `brctl show` 명령어를 이용하면 된다.

![packet-going-pods](https://cdn-images-1.medium.com/max/600/1*kh6BRLkxDqerh6wYLVLdTA.gif)

패킷이 `pod1`에서 `pod2`로 간다고 해보자.
1. 패킷이 `pod1` netns `eth0`을 떠나 root netns의 `vethxxx`로 들어간다.
2. ARP 리퀘스트를 사용해서 목적지를 발견하는 `cbr0`에게 던진다 "who has this IP?"
3. `vethyyy` 가 응답한다. 브릿지는 패킷을 어디로 보내야할지 이제 알게 되었다.
4. 패킷이 `vethyyy`로 도달하면, pipe-pair를 거쳐서 `pod2`의 netns에 도착한다.

docker도 동일한 방식으로 동작한다.

### Inter-node communication

pods는 노드 사이를 거쳐서 도착해야 한다. k8s는 그 방식에 대해서 신경써주지 않는다.
L2(노드간을 교차하는 ARP), L3(IP 라우팅 - 클라우드가 라우트 테이블을 제공하듯이), overlay 네트워크, 또는 carrier pigeons (전서구??)
( https://en.wikipedia.org/wiki/IP_over_Avian_Carriers )
( IP(Internet Protocol)을 전서구에 실어서 보내자! April fool 인듯)
모든 노드는 유일한 pod IP들의 CIDR 블록으로 할당되어 있어서, 다른 노드의 pod들 ip와 충돌하지 않는다.

대부분의 경우, 클라우드 환경에서 클라우드 프로바이더 라우트 테이블은 패킷이 정확한 목적지에 도착하도록 해준다.
많은 종류의 네트워크 플러그인들이 존재한다.

이제 두 노드가 있고, 각 노드는 다양한 네트워크 네임스페이스, 네트워크 인터페이스, 브릿지를 가지고 있다고 하자.

![](https://cdn-images-1.medium.com/max/1000/1*r27TvmTUKNvaLmahvTsLIQ.gif)
패킷이 `pod1`에서 `pod4`(다른 노드)로 간다고 가정해보자.
1. 패킷이 `pod1` netns `eth0`에서 root netns `vethxxx` 로 향한다.
2. `cbr0`을 통과하는데, `cbr0`은 목적지를 찾는 ARP 리퀘스트를 생성한다.
3. 패킷이 `cbr0`을 떠나 메인 네트워크 인터페이스 `eth0`으로 간다. 누구도 `pod4` IP를 가진 노드가 없기 때문이다. 
4. `node1` 머신을 떠난다. `src=pod1` 에서 `dst=pod4` 정보를 엮어서
5. 라우트 테이블은 각 노드의 CIDR블록을 셋업하고 있고, 패킷을 어떤 노드의 CIDR 블록이 `pod4` IP를 포함하고 있는지 찾는다.
6. 패킷이 메인 네트워크 인터페이스 `eth0`의 `node2`에 도착한다.
7. `pod4`가 `eth0`의 IP가 아니더라도, 노드가 IP와 엮여 설정되어 있으므로 패킷은 `cbr0`에게 포워딩된다. 
8. 노드의 라우팅 테이블 `pod4` IP와 매칭되는지 확인한다. 곧 노드의 CIDR블록의 목적지로서 `cbr0`를 찾아낸다. 
9. `route -n` 명령어를 이용하여 노드 라우트 테이블 리스트를 볼 수 있다. `cbr0`의 라우트를 보여줄 것이다.

![](https://cdn-images-1.medium.com/max/800/1*mU6x8n0V-vexvE-XFbvblQ.png)

10. 브릿지가 패킷을 가져가고 APR 리퀘스트를 하여 `vethyyy` IP를 찾는다.
11. 패킷이 pipe-pair 를 거쳐 `pod4`에 도착한다.



## part 2

...

## part 3

...