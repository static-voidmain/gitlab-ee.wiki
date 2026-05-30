# Quick Actions 소개
## Overview
GitLab Quick Action 은 [여기](https://docs.gitlab.com/user/project/quick_actions/) 에서 자세하게 확인이 가능합니다. 우리는 `Epic`, `Issue`, `Task` 등을 활용하고 있지 않아 `Merge Request` 에서 활용되는 것 중에서도 사용이 가능할 것으로 보여지는 `Quick Action`만 정리하였습니다. 

## Autocomplete characters

|Character | Autocompletes | Relevant matches shown |
|-- | -- | -- |
|~ | Labels | 20 |
|% | Milestones | 5 |
|@ | Users and groups | 10 |
|# | Issues | 5 |
|! | Merge requests | 5 |
|& | Epics | 5 |
|$ | Snippets | 5 |
|: | Emoji | 5 |
|/ | Quick actions | 100 |
|`*iteration:` | Iterations | 5 |

## Quick Actions
### 1. `blocked_by`
Epic, Incident, Issue, Merge request 에 의해서 차단할 수 있는 기능

기본적으로 `GitLab`의 `MR`은 pre-fix가 `!` 로 시작하는 번호형태로 되어 있습니다. (e.g. !123) 
만약 MR 작성에 순서를 정하고 싶다면 활용할 수 있습니다.

e.g.)

```txt
/blocked_by !123` or `/blocked_by group/project!123
```

### 2. `blocks`
해당 item(Epic, Incident, Issude, Merge Request) 등을 차단 할 수 있음

e.g.)
- 한개 merge request 추가
```txt
/blocks !123
```
 

### 3. `draft`
`Merge Request` 를 `draft` 형태로 만든다.

e.g.) 
```txt
/draft
```

### 4. `label`
라벨을 추가한다. 라벨은 `~`으로 시작하도록 한다. 물론 Label은 `~`없이 쓸 수는 있지만 라벨을 추가할 때 혼용해서 사용할 순 없다

e.g.) 
```txt
# case 1
/draft ~bug ~"high priority"
# case 2
/draft bug "high priority"
``` 
#case1,2는 가능 하지만 

```txt
# wrong case
/draft bug ~"high priority"
```
이렇게 `~`이 있는 것과 없는 것을 혼용해서 명기할 수 없다.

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

