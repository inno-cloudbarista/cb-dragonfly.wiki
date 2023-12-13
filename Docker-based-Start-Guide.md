- **Docker/ Docker-compose 설치**
  - https://docs.docker.com/engine/install 참고
  - https://docs.docker.com/compose/install 참고

- **Docker-compose 환경 변수 설정**

  ```
  $ vim /etc/hosts (아래 내용 추가)
     {{server IP}} cb-dragonfly-kafka cb-dragonfly-influxdb cb-dragonfly-kapacitor
  ```
- **멀티클라우드 모니터링 프레임워크(cb-dragonfly) config.yaml 설정 (릴리즈별 문서 참고)**
  * [CB-Dragonfly Server Configuration(~affogato)](cb-dragonfly-server-configuration-affogato)
  * [CB-Dragonfly Server Configuration(cafelatte)](cb-dragonfly-server-configuration-cafelatte)
  * [CB-Dragonfly Server Configuration(cortado)](cb-dragonfly-server-configuration-cortado)
  * [CB-Dragonfly Server Configuration(0.8.0)](cb-dragonfly-server-configuration-0.8.0)

- **멀티클라우드 모니터링 프레임워크(cb-dragonfly) Docker-Compose 실행**

  ```
  $ cd ~/cb-dragonfly
  $ sudo make compose-up (cb-dragonfly 프로젝트 이미지 빌드 및 컨테이너 실행)
  ```

- **멀티클라우드 모니터링 프레임워크(cb-dragonfly) Docker-Compose 중지**

  ```
  $ cd ~/cb-dragonfly
  $ sudo make compose-rm (cb-dragonfly 컨테이너 중지 및 삭제)
  ```

- **멀티클라우드 모니터링 프레임워크(cb-dragonfly) Docker-Compose Makefile**
  - https://github.com/inno-cloudbarista/cb-dragonfly/blob/master/Makefile