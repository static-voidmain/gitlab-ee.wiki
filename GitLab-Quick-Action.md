## 1. Quick Action
### 1. `blocked_by`
Epic, Incident, Issue, Merge request 에 의해서 차단할 수 있는 기능

기본적으로 `GitLab`의 `MR`은 pre-fix가 `!` 로 시작하는 번호형태로 되어 있습니다. (e.g. !123) 
만약 MR 작성에 순서를 정하고 싶다면 활용할 수 있습니다.

e.g.)
`/blocked_by !123` or `/blocked_by group/project!123`

### 2. `blocks`
해당 item(Epic, Incident, Issude, Merge Request) 등을 차단 할 수 있음

e.g.)
`/blocks #123` or `/blocks !123`

### 3. `draft`
`Merge Request` 를 `draft` 형태로 만든다.

e.g.) `/draft`

### 4. `label`
라벨을 추가한다. 라벨은 `~`으로 시작하도록 한다. 물론 Label은 `~`없이 쓸 수는 있지만 라벨을 추가할 때 혼용해서 사용할 순 없다

e.g.) `/draft ~bug ~"high priority"` or `/draft bug "high priority"` 가능한다. 하지만 `/draft bug ~"high priority"` 이렇게 `~`이 있는 것과 없는 것을 혼용해서 명기할 수 없다.

### 5. `reassign`

### 6. `reassign_reviewer`

### 7. `relabel`

### 8. `run_pipeline`

### 9. `shrug`
`¯\_(ツ)_/¯`을 comment 로 삽입합니다.

### 10. `tableflip`
`(╯°□°)╯︵ ┻━┻` 를 comment를 추가
 
### 11. `target_branch`
`MR`의 대상 `branch`를 지정할 수 있습니다.

e.g.)
`/target_branch main`

## 2. `Commit comments`
`commit`을 할 때 메세지로 `quick action` 으로 `tag`와 `message`를 암길 수 있습니다.

e.g.)
```txt
Ready for release after security fix.
/tag v2.1.1 Security patch release
```  

