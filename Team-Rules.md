### ⏰ Routine
* **am 10:00** 회의 진행, 코드 리뷰, merge
* **pm 12:00** 점심 시간 (1시간)
* **pm 03:00** 휴식 시간 (15분)
* **pm 06:00** 저녁 시간 (2시간)
* **pm 09:00** KPT 회고 작성, 코드 리뷰
* **pm 10:00** Dev Log 작성, Error Handling Log 작성

### 🤗 Communication
- 질문자에 대한 호응을 잘 해준다.
- 이해가 가지 않으면 바로 말하여 이해하고 넘어간다.
- 상대방의 말을 끊지 않는다.
- 상대방의 말에 불쾌했다면 바로 말하여 해결한다.
- 회의에 지각할 시 모두 납득할 만한 구체적인 이유를 말한다.
- 의견 대립 시 다수결로 결정한다. 만약 의견이 2:2로 갈릴 시, 사다리타기를 통해 결정한다.

### 💬 Commit message
- Initial commit
- Add: features
- Update: features
- Remove: files or codes
- Fix: a bug or typos
- Refactor: code

### <img src="https://media.discordapp.net/attachments/831481282185527349/884434717947076668/677806.png" width="25" height="25" /> Branch
- feature/이슈번호-이름 (dev에 병합)
- hotfix/이슈번호-이름 (main에 병합)


### ✏️ 변수 이름
- variableName (camelCase)

### ✏️ 파일 이름
- Page & Component: FileName (PascalCase)
- Etc.: fileName (camelCase)

### 📦 node & npm version
- node: v16.7.0
- npm: v7.21.0

### 📄 .prettierrc
<details>
<summary>Back & Front</summary>

```json
{
  "arrowParens": "always",
  "bracketSpacing": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "semi": true,
  "singleQuote": true,
  "endOfLine": "lf",
  "useTabs": false
}

```
</details>

### 📄 .eslintrc
<details>
<summary>Back</summary>

```json
{
  "plugins": ["prettier"],
  "extends": ["eslint:recommended", "plugin:prettier/recommended"],
  "parserOptions": {
    "ecmaVersion": 2017,
    "sourceType": "script",
    "ecmaFeatures": {
      "jsx": false
    }
  },
  "env": {
    "browser": false,
    "node": true,
    "es6": true
  },
  "ignorePatterns": ["node_modules/"],
  "parser": "babel-parser"
}


```
</details>

<details>
<summary>Front</summary>

```json
{
  "parser": "babel-eslint",
  "parserOptions": {
    "ecmaVersion": 2021,
    "sourceType": "module",
    "ecmaFeatures": {
      "jsx": true
    }
  },
  "env": {
    "browser": true,
    "node": true,
    "es6": true
  },
  "extends": ["plugin:react/recommended", "prettier"],
  "plugins": ["import", "react-hooks"],
  "rules": {
    "jsx-a11y/label-has-associated-control": "off",
    "jsx-a11y/anchor-is-valid": "off",
    "no-console": "off",
    "no-underscore-dangle": "off",
    "react/forbid-prop-types": "off",
    "react/jsx-filename-extension": "off",
    "react/jsx-one-expression-per-line": "off",
    "object-curly-newline": "off",
    "linebreak-style": "off",
    "no-param-reassign": "off",
    "no-unused-vars": "off",
    "spaced-comment": "off",
    "consistent-return": "off",
    "import/prefer-default-export": "off",
    "import/named": "off",
    "react/prop-types": "off",
    "react/display-name": "off"
  }
}

```
</details>




