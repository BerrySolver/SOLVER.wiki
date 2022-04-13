![image](https://user-images.githubusercontent.com/45550607/127493916-e2f4d237-272a-439f-903c-a66ea4261788.png)

**당신은 특별하다. 당신의 질문과 답변도 특별하다.**
> 사소하지만 나에겐 어려운 문제를 해결하지 못해 답답했던 적 있으신가요? 혹은 하나 때문에 막혀서 진도가 안가는 경우는 있으셨나요?<br><br>
> 언제든 내 질문을 해결하고, 실시간으로 맞춤형 답변을 얻어보세요!<br>
> 그렇게 성장한 여러분은 다른 이의 고민을 해결해주며 경력 쌓기를 시작할 수 있습니다. <br><br>
> 누구든 해결사를 찾고, 해결사가 되어보세요.

<br><br>

## 프로젝트 목차
- [솔버(Solver)](#솔버solver)
	- [프로젝트 목차](#프로젝트-목차)
	- [1️⃣ 프로젝트 소개](#1️⃣-프로젝트-소개)
		- [📋 기술 스택](#-기술-스택)
		- [🎨 디자인](#-디자인)
	- [2️⃣ 프로젝트 파일 구조](#2️⃣-프로젝트-파일-구조)
		- [Back](#back)
		- [Front](#front)

<br><br>

## 1️⃣ 프로젝트 소개

1. 일정 : 2021-07-12 ~ 2021-08-20 (총 6주)
   - Sub1 : 2021-07-12 ~ 2021-07-16
   - Sub2 : 2021-07-19 ~ 2021-07-30
   - Sub3 : 2021-08-02 ~ 2021-08-20 (🔥 NOW 🔥)


<br><br>

### 📋 기술 스택

- SCM : Gitlab
- Issue : Jira
- Communication : Mattermost
- Design/UI/UX : Adobe Photoshop, Figma

<br>

- OS : Windows 10
- DB : MySQL 8.0.22
- Cloude : AWS EC2, Ubuntu 20.04.2 LTS, Docker 20.10.7

**Back-End**
  - Java : Open-JDK zulu 8.33.0.1
  - SpringBoot Gradle: 7.1.1
  - Spring Tool Suite : 3.9.14
  - Jar : lombok 1.18.20
  - Library : [Kurento 2.0](https://github.com/Kurento/kurento-tutorial-java)

**Front-End**
  - html5, CSS3, JavaScript (ES6)
  - Vue : 2.6.11
  - vuex : 3.4.0
  - Node.js : 14.17.3
  - Visual Studio Code 1.58

<br>

### 🎨 디자인
- [Notion에서 크게보기](https://www.notion.so/danghyeona/6369d09c85a243a299d7402a2e4d8944)

![image](https://user-images.githubusercontent.com/45550607/127514001-020a11cc-e660-476f-8a09-7137fdec219f.png)

<br><br>

## 2️⃣ 프로젝트 파일 구조

### Back

```
com
└── solver
	├── api
	│   ├── controller
	│   ├── service
	│   ├── request
	│   └── response
	│
	├── common
	│   ├── util
	│   ├── exception
	│   ├── model
	│   └── auth
	│
	├── config
	│
	└── db
	    ├── entity
	    └── repository
```

### Front

```
solver-frontend
	├── node_modules
	├── public
	└── src
		├── assets
	     	├── router
		├── components
		│	├── groups
		│	├── main
		│	├── profiles
		│	└── questions
		├── router
		├── store
		│	└── modules
		└── views
			├── auth
			├── groups
			├── main
			├── notifications
			├── profiles
			├── questions
			├── reports
			└── solvers
```