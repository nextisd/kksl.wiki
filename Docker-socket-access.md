### Peer -> core.yaml 
### "volumes : /var/run/docker.sock:/var/run/docker.sock" 설정 추가

* 도커 컨테이너간의 통신을 위해서 도커 소켓을 컨테이너에 마운트
* 다른 프로세스가 도커 소켓을 access할수 있을 경우, 보안에 문제가 있다고 지적

_https://raesene.github.io/blog/2016/03/06/The-Dangers-Of-Docker.sock/_

