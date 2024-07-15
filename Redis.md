# Redis : 가장 많이 사용되는 Caching solution

## Cache

- 데이터의 원래 소스보다 더 빠르고, 효율적으로 접근할 수 있는 임시 데이터 저장소
- 주로 데이터를 탐색하는 데 소요되는 시간을 줄이기 위해 사용함
- 같은 데이터를 재사용 할 때 사용하면 좋으며, 최소 한 번 이상 데이터를 재사용 할 때 캐싱의 의미가 있음
- 변동성이 적은 데이터를 캐싱할 때 효율성이 더욱 올라감

![https://www.youtube.com/watch?v=92NizoBL4uA](https://prod-files-secure.s3.us-west-2.amazonaws.com/b261690e-35c5-47ac-b91e-caa15b7c1215/d39ba794-d0d8-44f8-84f5-a1ec43ce137b/Untitled.png)

https://www.youtube.com/watch?v=92NizoBL4uA

## Redis를 cache로 사용하는 이유?

- 가장 빈번하게 쓰이는 caching 솔루션
- 메모리 기반(in-memory)의 데이터 저장소
⇒ 보다 빠르게 데이터에 접근할 수 있는 장점이 있음
⇒ 평균 작업속도가 1ms가 안될 만큼 매우 빨라서 지연속도가 감소하고 처리량이 증가함
- 단순한 데이터 구조
⇒ 데이터를 단순히 key-value 형태로 저장할 수 있기 때문에 사용이 편리
⇒ 데이터의 종류에 제약이 거의 없이 저장할 수 있음

## Redis caching strategy

(https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/Strategies.html)

캐싱 전략은 데이터의 유형 및 데이터에 대한 접근 패턴을 고려해서 선택해야 함

### 읽기 전략

- Look-aside(Lazy loading)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/b261690e-35c5-47ac-b91e-caa15b7c1215/186c33ae-b048-4e25-b410-0835438eb4e0/Untitled.png)
    

- 클라이언트가 데이터를 요청할 때 cache에 올려놓는 전략으로, 사용자가 찾는 데이터가 cache에 없을 때만 cache에 데이터를 올리므로 lazy loading이라고 함
- 요청한 데이터가 cache에 있다면(cache hit) cache에 있는 데이터를 반환받음
    - 요청한 데이터가 cache에 없다면(cache miss) DB로 가서 데이터를 반환하고, 해당 데이터를 cache에 저장함
- 장점
    - 요청한 데이터들만 캐싱이 됨
    - cache miss가 발생하더라도 치명적 오류가 발생하지 않음. cache miss가 발생하더라도 DB에서 최신 데이터에 접근할 수 있고, 이후 cache에 올리면 다시 캐싱이 되기 때문
    - Redis가 다운되어 cache를 사용하지 못하더라도 DB로 접근하여 데이터를 가져올 수 있어 안정성에 크게 위협이 되지 않음
- 단점
    - Cache miss가 일어날 때에만 cache에 데이터를 올리기 때문에, cache의 데이터가 항상 최신일 것이란 보장을 할 수 없음
    - DB에만 새로운 데이터를 대량으로 저장할 경우, 이를 가져오면서 성능 저하가 생길 수 있음. 이를 예방하기 위해 cache warming(데이터를 cache로 미리 올려놓는 방식)을 진행할 수 있음

### 쓰기 전략

- Write-around
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/b261690e-35c5-47ac-b91e-caa15b7c1215/efe197ba-89ac-4988-9ba6-1d670706ef49/Untitled.png)
    
- DB에만 데이터를 저장함. 이 경우, cache의 대이터가 항상 최신으로 유지된다는 보장은 없음

- Write-through
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/b261690e-35c5-47ac-b91e-caa15b7c1215/edfe8fdb-377d-4086-9bac-7ce0f28f1ee0/Untitled.png)
    
- DB에 데이터를 저장할 때마다 cache에 데이터를 함께 저장하므로, DB를 확인할 필요 없이 cache만 확인함
- cache가 DB와 마찬가지로 항상 최신 데이터를 유지하지만, 데이터를 DB에 저장 시 항상 두 과정을 거쳐야 하기 때문에 상대적으로 속도가 느리게 느껴질 수 있음
- cache에 저장된 데이터가 재사용 될 가능성이 없을때도 무조건 저장이 되므로 메모리가 낭비된다고 볼 수 있기에, 이를 방지하기 위해 expire time(TTL, cache애 올린 데이터를 일정 시간 이후 날리겠다는 의미)을 설정할 수도 있음

## Redis Data type

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/b261690e-35c5-47ac-b91e-caa15b7c1215/e007a65f-2dce-4c4f-b399-fd01f2d17e1d/Untitled.png)

***

## ** Redis에 데이터를 영구 저장하는 방법

Redis는 In-memory 기반의 데이터 저장소이기 때문에, 서버가 리셋되어 Redis instance가 재시작한다면 기존의 데이터들이 전부 유실됨
때문에, 만약 Redis를 cache 이외의 용도로 사용하려면 데이터 백업이 필요함

### Redis Persistence Option

- AOF(Append Only File)
    - 데이터를 변경하는 command 전부를 Redis Protocol 형태의 파일로 저장함
- RDB
    - 저장 당시의 메모리 내의 데이터를 사진 찍듯 snapshot 형식의 binary 파일로 저장

Cache Stampede?

TTL이 너무 짧을 경우, duplicate read와 duplicate write 현상이 발생할 수 있음

ex) 티켓링크의 경우, 인기있는 공연의 자리를 구매하기 위해 여러개의 어플리케이션이 연결되는데..
이때 TTL이 짧아 캐싱 데이터가 사라지면 해당 어플리케이션이 거의 동시에 DB로 몰려서 한 데이터를 여러번 읽으려 하게 되고, 여러번 읽은 데이터를 또 캐시에 여러번 올려놓으려 하면서 duplicate read/write 현상이 생겨 성능이 급격하게 저하될 수 있음
