# Quick Actions 소개
## Overview
GitLab Quick Action 은 [여기](https://docs.gitlab.com/user/project/quick_actions/) 에서 자세하게 확인이 가능합니다. 우리는 `Epic`, `Issue`, `Task` 등을 활용하고 있지 않아 `Merge Request` 에서 활용되는 것 중에서도 사용이 가능할 것으로 보여지는 `Quick Action`만 정리하였습니다. 

## Autocomplete characters
`Autocomplete`를 알아 둬야 할 것은 `Merge Request` 작성시에 편리하게 사용할 수 있기 때문입니다.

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

## Parameters
대부분의 `quick actions` 들은 파라메터(Parameter)를 필요로 합니다. 예를 들어 `/assign` `quick action`은 사용자명(`username`)을 필요로 합니다. GitLab에서는 [Autocomplete-characters](#Autocomplete-characters)을 사용하면 빠르게 파라메터를 삽입할 수 있게됩니다.

그런데 직접 파라미터를 입력하는 경우에는 아래 열거하는 경우를 제외하고 반드시 `"`으로 감싸서 입력해야 합니다.
- ASCII letters
- Numbers (0-9)
- Underscore(`_`), hyphen(`-`), question mark(`?`), dot(`.`), ampersand(`&`) or at(`@`)

## Quick Actions

### 1. `assign` 
`MR`의 `assignee`를 한 명 또는 여러명을 지정할 수 있습니다.

```txt
/assign @453111
```

```txt
/assign @453111 @453112
```

마지막으로 `MR`을 작성하는 당사자를 `asignee`로 지정하려면 아래와 같이 하면 됩니다.

```txt
/assign me
```

### 2. `assign_reviewer` 
한명 또는 여러명의 `reviewer`를 지정하거나 지정된 `reviewer`에게 `review`를 요청합니다.

```txt
/assign_reviewer @453111
```

```txt
/assign_reviewer @453111 @453112
```

마지막으로 `MR`을 작성하는 당사자를 `assign_reviewer`로 지정하려면 아래와 같이 하면 됩니다.

```txt
/assign_reviewer me
```

#### 추가상세
- 해당 사용자가 reviewer가 아닌 경우 reviewer 로 지정해야 합니다.
- 이미 reviewer인 사용자에게 새 리뷰 작성을 요청합니다(리뷰 상태를 초기화하고 알림을 보냅니다).
- 사용자 이름을 공백으로 구분하면 한 번의 명령으로 여러 사용자를 지정할 수 있습니다.
- `/reviewer`는 이 명령어의 별칭이기도 합니다.
- 검토자를 교체하려면 다음을 사용하세요 [/reassign_reviewer](#8-reassign_reviewer).
- 리뷰어를 삭제하려면 를 사용하세요 [/unassign_reviewer](#16-unassign_reviewer).
- 더 자세한 내용은 다음을 참조하세요 [/request_review](#10-request_review).

### 3. `blocked_by`
Epic, Incident, Issue, Merge request 에 의해서 차단할 수 있는 기능

기본적으로 `GitLab`의 `MR`은 pre-fix가 `!` 로 시작하는 번호형태로 되어 있습니다. (e.g. !123) 
만약 MR 작성에 순서를 정하고 싶다면 활용할 수 있습니다.

e.g.)

```txt
/blocked_by !123` or `/blocked_by group/project!123
```

### 4. `blocks`
해당 item(Epic, Incident, Issude, Merge Request) 등을 차단 할 수 있음

e.g.)
- 한개 merge request 추가
```txt
/blocks !123
```

### 5. `draft`
`Merge Request` 를 `draft` 형태로 만든다.

e.g.) 
```txt
/draft
```

### 6. `label`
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

### 7. `reassign`
`MR`의 `assignee` 를 변경할 수 있습니다. 사용법은 [1. `assign`](#1-assign)과 동일합니다.

### 8. `reassign_reviewer`
`MR`의 `reassign_reviewer` 를 변경할 수 있습니다. 사용법은 [2. `assign_reviewer`](#2-assign_reviewer) 또는 [10. `request_reviewer`](#10-request_reviewer) 과 동일합니다.

### 9. `relabel`
`MR`의 `label`을 변경할 수 있습니다. 사용법은 [6. `label`](#6-label)과 동일합니다.

### 10. `requeste_reviewer`
`MR`에서 `reviewer`를 지정합니다. 사용법은 [2. `assign_reviewer`](#2-assign_reviewer)을 참고합니다. `requeset_reviewer`는 `assign_reviewer`의 `alias` 명기되어 있습니다.

### 11. `run_pipeline`
`MR` 에서 `pipeline` 을 구동합니다. 

e.g.)
```txt
/run_pipeline
```

#### 추가상세
- `pipeline`은 비동기로 실행되고 바로 다음의 명령을 실행합니다.
- `MR`을 위하여 pipeline 생성 권한이 필요합니다.
- 다음 `Quick actions`와 결합하여 사용가능합니다. 예를들어 `pipeline` 동작후에 자동으로 merge 하게 하려면 아래와 같이 작성하면 됩니다.

e.g.)
```txt
/run_pipeline
/merge
```

### 12. `shrug`
`¯\_(ツ)_/¯`을 comment 로 삽입합니다.

e.g.)
```txt
/shrug
```

### 13. `tableflip`
`(╯°□°)╯︵ ┻━┻` 를 comment를 삽입합니다.
 
e.g.)
```txt
/tableflip
```

### 14. `target_branch`
`MR`의 대상 `branch`를 지정할 수 있습니다.
 
e.g.)
```txt
/target_branch main
```

### 15. `unassign`
담당자를 제거합니다. 그룹으로 `asignee`를 지정하였지만 그 중 특정 사용자를 제하고 싶을 때 사용 가능합니다.

e.g.)
```txt
# `group-user` has serveral users.
# @1234 @1235 @1237 @1236

/assign @group-user
/unassign @1237
```

### 16. `unassign_reviewer`
리뷰어를 제거합니다. 그룹으로 `reviewer`를 지정하였지만 그 중 특정 사용자를 제하고 싶을 때 사용 가능합니다.

e.g.)
```txt
# `group-user` has serveral users.
# @1234 @1235 @1237 @1236

/assign_reviewer @group-user
/unassign_reviewer @1237
```

## 2. `Commit comments`
`commit`을 할 때 메세지로 `quick action` 으로 `tag`와 `message`를 남길 수 있습니다.

e.g.)
```txt
Ready for release after security fix.
/tag v2.1.1 Security patch release
```  

