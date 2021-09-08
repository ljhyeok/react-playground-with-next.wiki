# nvm 설정
node 버전에 따라 npm을 통해 다운 받은 라이브러리가 제대로 동작하지 않을 수 있다.  
이를 해결하기 위해서는 node 버전을 관리해주는 [nvm](https://github.com/nvm-sh/nvm)을 이용하면 node 버전을 관리하기 훨씬 수월하다.    
특히나 회사에서는 여러 프로젝트를 진행하고 있고, 각 프로젝트는 생성되는 시기나 초기 개발자에 의해 node 버전이 정해지기 때문에  
프로젝트마다 node 버전 세팅이 불가피한 부분이다.  

이를 해결하기 위해서는 `.nvmrc`라는 파일을 이용해서 터미널 창이 열릴 때마다, node 버전을 자동으로 세팅되게끔 해주면 된다.  
터미널 창이 열릴 때마다, 쉘 스크립트를 돌릴 수 있는데 `zsh`이면 `~/.zshrc` 파일을 `bash`이면 `~/.bashrc`에 node 버전을 자동 설정하는 스크립트를 추가하면 된다.  

1. `.nvmrc` 파일을 프로젝트 루트 디렉토리에 생성하고 그 파일에 node 버전명을 명시하면 된다. 예를 들어 `14.7.3`만 명시하면 된다.
2. 이제 쉘 스크립트 명령어를 추가하면 된다. 어떤 고마우신 분이 자기 블로그에 잘 정리해주었다. [참고](https://hyeok999.github.io/2020/06/02/NVM/)

zsh 기준 
```bash
autoload -U add-zsh-hook
load-nvmrc() {
  local node_version="$(nvm version)"
  local nvmrc_path="$(nvm_find_nvmrc)"

  if [ -n "$nvmrc_path" ]; then
    local nvmrc_node_version=$(nvm version "$(cat "${nvmrc_path}")")

    if [ "$nvmrc_node_version" = "N/A" ]; then
      nvm install
    elif [ "$nvmrc_node_version" != "$node_version" ]; then
      nvm use
    fi
  elif [ "$node_version" != "$(nvm version default)" ]; then
    echo "Reverting to nvm default version"
    nvm use default
  fi
}
add-zsh-hook chpwd load-nvmrc
load-nvmrc
```
 
bash 기준
```bash
find-up () {
    path=$(pwd)
    while [[ "$path" != "" && ! -e "$path/$1" ]]; do
        path=${path%/*}
    done
    echo "$path"
}

cdnvm(){
    cd "$@";
    nvm_path=$(find-up .nvmrc | tr -d '[:space:]')

    # If there are no .nvmrc file, use the default nvm version
    if [[ ! $nvm_path = *[^[:space:]]* ]]; then

        declare default_version;
        default_version=$(nvm version default);

        # If there is no default version, set it to `node`
        # This will use the latest version on your machine
        if [[ $default_version == "N/A" ]]; then
            nvm alias default node;
            default_version=$(nvm version default);
        fi

        # If the current version is not the default version, set it to use the default version
        if [[ $(nvm current) != "$default_version" ]]; then
            nvm use default;
        fi

        elif [[ -s $nvm_path/.nvmrc && -r $nvm_path/.nvmrc ]]; then
        declare nvm_version
        nvm_version=$(<"$nvm_path"/.nvmrc)

        declare locally_resolved_nvm_version
        # `nvm ls` will check all locally-available versions
        # If there are multiple matching versions, take the latest one
        # Remove the `->` and `*` characters and spaces
        # `locally_resolved_nvm_version` will be `N/A` if no local versions are found
        locally_resolved_nvm_version=$(nvm ls --no-colors "$nvm_version" | tail -1 | tr -d '\->*' | tr -d '[:space:]')

        # If it is not already installed, install it
        # `nvm install` will implicitly use the newly-installed version
        if [[ "$locally_resolved_nvm_version" == "N/A" ]]; then
            nvm install "$nvm_version";
        elif [[ $(nvm current) != "$locally_resolved_nvm_version" ]]; then
            nvm use "$nvm_version";
        fi
    fi
}
alias cd='cdnvm'
cdnvm
```

# storybook 설정
[storybook](https://storybook.js.org/docs/react/get-started/introduction)은 UI design system을 구축하기에 좋은 프레임워크이다.  
나의 경우엔 개발한 React 컴포넌트를 문서화 시킬 때, 굉장히 유용했다.  
설정 또한 매우 간단했다. 
루트 디렉토리 경로에서 아래와 같은 명령어만 실행하면 충분했다.

```bash
# storybook setting
npx sb init

# storybook start
yarn storybook
```

물론 storybook도 별도의 webpack dev server로 실행 되기 때문에, typescript를 사용 중이라면 해당 프로젝트의 tsconfig.json을 읽어 들일 수 있도록 설정이 필요하다.  
해당 설정은 `.storybook/main.js`에서 확인 할 수 있다.  

# prettier & eslint 설정
해당 설정을 하면 일관성 있는 코드와 안티 패턴을 쉽게 검출 할 수 있다.
2개를 같이 설정하다 보면 충돌나는 경우도 있기 때문에 `eslint-plugin-prettier`, `eslint-config-prettier` 를 설치해서 설정을 해준다.  
그리고 사용하고 있는 ide에서 extension을 설치해서 사용하면 된다.  
[참고](https://promm.dev/tool/prettier-eslint/)

# husky 설정
[husky 설정 방법](https://www.huskyhoochu.com/npm-husky-the-git-hook-manager/)  
husky는 `git hook`을 유연하게 사용할 수 있도록 도와줍니다.  
그래서 저는 commit이 되기 전에, commit 하려는 파일을 자동으로 prettier 적용시키도록 설정해놨습니다.  
설정한 절차는 아래와 같습니다.  

1. 필요한 node 패키지 설치 (저는 yarn을 이용했습니다.)
```bash
yarn add husky lint-staged prettier
```

2. 루트 디렉토리에 `.lintstagedrc` 파일 생성.(폴더 구조에 맞게 알맞게 설정)  
```
"src/**/*.{js,jsx,json,ts,tsx}": ["prettier --write", "git add"]
```

3. husky 설정(터미널에 아래 명령어 실행)
```bash
npx husky install && rm -rf .git/hooks && ln -s ../.husky .git/hooks
```

4. package.json 파일에서 scripts에 추가
```
"format": "lint-staged"
```

5. commit 전에 수행할 명령어 등록
```bash
npx husky add .husky/pre-commit "npm run format"
```

# (optional)vscode 
* debugging 모드로 웹 브라우저 실행
  * [tasks.json](go.microsoft.com/fwlink/?LinkId=733558)
```json
{
    // See https://go.microsoft.com/fwlink/?LinkId=733558
    // for the documentation about the tasks.json format
    "version": "2.0.0",
    "tasks": [
        {
            "label": "(Start) Webpack Dev Server",
            "identifier": "start_server_task",
            "type": "npm",
            "script": "start_server",
            "promptOnClose": true,
            "problemMatcher": []
        }
    ]
}
```

* launch.json (example)
```json
  
{
    "version": "0.2.0",
    "configurations": [
      {
        "type": "chrome",
        "request": "launch",
        "name": "Launch Chrome Debugger",
        "port": 9222,
        "url": "http://localhost:8080/",
        "webRoot": "${workspaceRoot}/src",
        "sourceMaps": true,
        "timeout": 15000,
        "trace":"verbose"//,
        //"preLaunchTask": "start_server_task"
      }
    ]
}
```