사실 fork해서 PR을 올리는 방식은 복잡해서 추천드리지 않습니다.

다만, 다른 오픈소스에 기여하실 일이 있다면 이런 방식을 사용해야 하기 때문에,

연습삼아 스터디 레포에 PR을 날리는 건 좋은 방법이라 생각됩니다.

실수로 문제가 생겨도 괜찮아요. 원래 깃은 한번씩 실패하면서 실력이 늘어요.

문제가 생기면 -> 진도에게 알려주세요. 삽들고 갑니다. 

## 1. malgamlee/algorithm을 fork 합니다

<img width="797" alt="image" src="https://user-images.githubusercontent.com/50068946/166637100-d63c2484-818b-456c-9331-b7eda3f79135.png">

`malgamlee`의 algorithm 레포지토리를 `mimseong`의 algorithm로 fork했습니다.

## 2. 코드 파일을 올립니다

올리는 방식은 기존 형식 그대로 날짜 폴더를 만들어서 하위에 코드를 올립니다.

<img width="209" alt="Screen Shot 2022-05-04 at 4 16 35 PM" src="https://user-images.githubusercontent.com/50068946/166637299-b01c8459-77a9-4ae7-94c3-6febfd15dc7f.png">


연습삼아 기존에 존재하는 `2022-05-03` 폴더에 test.cpp 파일을 추가했고, 새로운 `2022-05-04` 폴더를 만들어서 test.cpp 파일을 추가했습니다. 

### 3. push 합니다

<img width="563" alt="image" src="https://user-images.githubusercontent.com/50068946/166637812-cc5299dd-121e-42d1-ae48-67cc6ba82afc.png">

하던 그대로 하시면 됩니다.
1. 코드를 커밋한다 `git commit`
2. 커밋을 푸쉬한다 `git push`

저는 약어를 사용해서 `git commit` == `gc`, `git push` == `gp`입니다. 

본인 레포에 변경사항을 푸쉬합니다. (저는 mimseong이라 mimseong의 algorithm 레포에 푸쉬했습니다)

### 4. PR을 올립니다

<img width="814" alt="image" src="https://user-images.githubusercontent.com/50068946/166638433-e2bb66a1-07d6-4a00-a922-95e9f6d5345e.png">


`malgamlee/algorithm`의 New pull request 버튼을 누릅니다


<img width="813" alt="image" src="https://user-images.githubusercontent.com/50068946/166638541-1902ac8c-2a07-40bc-bd0a-5060ad07cde9.png">


저희는 fork한 레포에서 `malgamlee`의 레포로 PR을 날릴 것이기 때문에 `compare across forks`를 눌러줍니다. 


<img width="803" alt="image" src="https://user-images.githubusercontent.com/50068946/166638721-d302d9fe-7e13-4ca3-8b02-8e56660c1c18.png">


마지막으로 `mimseong/algorithm`의 `main` 브렌치에서 `malgamlee/algorithm`의 `main` 브랜치로 머지를 요청하는 PR을 날립니다.

### 5. 끝

PR이 머지되기를 기다립니다.

### 6. 변경사항 본인의 레포에 업데이트 하기

이제 말감의 main은 항상 최신버젼을 유지합니다! 로컬의 main 브랜치를 업데이트 해봅시다.

![IMG_50AC93B012B7-1](https://user-images.githubusercontent.com/50068946/166639747-24deadd0-b12d-4869-8cc7-9c7c48698487.jpeg)

현재 상태입니다. 말감의 main 브랜치는 최신 상태이지만 mimseong의 main 브랜치는 업데이트가 되지 않았습니다.

![IMG_DA821E6E58E0-1](https://user-images.githubusercontent.com/50068946/166639753-5dd55f41-5d54-454a-8faf-94f54fc29758.jpeg)

그래서 저희는 말감의 레포를 upstream으로 연결하고 main 브렌치를 업데이트 해야 합니다.

<img width="555" alt="image" src="https://user-images.githubusercontent.com/50068946/166640356-f6394cec-0e2b-4112-b348-d4e2d91570f5.png">

```
git remote add upstream https://github.com/malgamlee/algorithm.git
```

먼저 remote로 말감 레포를 upstream으로 연결합니다. (최초 한 번만 연결하면 됩니다)

<img width="397" alt="Screen Shot 2022-05-04 at 4 58 17 PM" src="https://user-images.githubusercontent.com/50068946/166642631-6ac4be17-9b95-4f4a-a16d-69ae21472b57.png">

다음으로 말감의 main을 로컬에 업데이트 합니다

```
git fetch upstream main
```

이제 마지막으로 나의 main 브랜치를 upstream의 main 브랜치로 업데이트 하면 된다. 

```
git rebase upstream/main
```

어려우면 저에게 연락 주세요...
복잡하게 설명한 거 같아서 추후 수정 예정




