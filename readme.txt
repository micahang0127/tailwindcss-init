


* [초기 설정]

    1. tailwind 설치
        : cdn 방식 
            html 파일 <head>에 아래 script 추가 
            <script src="https://cdn.tailwindcss.com"></script>


    2. 스니펫 설정

        1) command + shift + p  
            ->  "snippet" 검색
            ->  "코드 조각: 코드 조각 구성 Snippets:Configure Spippets" 선택
            ->  "html" 검색 
            ->  "html(HTML)" 선택
            ->  그럼  <html.json> 파일이 생길거고, 
            ->  <html.json> 파일 내용 수정 (html.json 파일 참고)


        추가) 스니펫 쉽게 작성하기 
            [!]
            snippet 코드생성 사이트 사용해서 스니펫 작성하기 (구글에서 "snippet generator" 입력)
		    : https://snippet-generator.app/?description=&tabtrigger=&snippet=&mode=vscode






* [확장 프로그램 설치] 
    : VSCode 에서 설치하고 툴(vscode) 재시작 해야 함


    - Tailwind CSS Intellisense
        : tailwind css 를 입력할 때 아래 자동완성 기능
        : Tailwind config file 이 root 폴더에 있어야 사용이 됨.
          그런데 cdn 방식으로 설치했으면 해당 파일이 없으므로 root 에 [tailwind.config.js] 파일 작성.

          [tailwind.config.js]
            /** @type {import('tailwindcss').Config} */
            module.exports = {
                content: ["./src/**/*.{html,js}"],
                theme: {
                    extend: {},
                },
                plugins: [],
            }


         

    - Korean Language Pack for Visual Studio
        : VSCode에 한국어를 지원해 줌
        : 언어를(영/한) 다시 변경 할 때는 
            command + shift + p 하고  ->  "display lang" 검색  ->  언어선택



    - Prettier
        
    - Live Server
            




* [추가 설정]


    - [ .vscode/settings.json ]
        {
            "liveServer.settings.port": 5501,
            "editor.formatOnSave": true,
            "editor.tabSize": 2,
            "editor.defaultFormatter": "esbenp.prettier-vscode"
        }



    - [ .prettierrc ]

        {
            "semi": true,
            "singleQuote": true,
            "tabWidth": 2,
            "useTabs": false,
            "trailingComma": "es5",
            "printWidth": 80,
            "bracketSpacing": true,
            "arrowParens": "always",
            "endOfLine": "lf"
        }





* [사용]

    - 사용자정의로 사용할 수 있다. 
        : html 파일 <head>에 아래 script 추가
            추가)
                <script>
                    tailwind.config = {
                        theme: {
                            extend: {
                                colors: {
                                    customblue: 'blue'
                                }
                            }
                        }
                    }
                </script>
            
            사용) <body> 에서 class에 명시해서 사용

                <h1 class="text-customblue">hello</h1>
        





* [참고]
    짐코딩 
    [github]: https://github.com/gymcoding/lean-tailwindcss
    [Notion]: https://gymcoding.notion.site/Tailwind-CSS-1146a10d310b80d986c6ec6efc0ca43b
    [유튜브 강의]: https://www.youtube.com/watch?v=sOiuZQo93cU
    [인프런 강의]: https://www.inflearn.com/course/tailwindcss-%EC%99%84%EC%A0%84%EC%A0%95%EB%B3%B5-%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4-%EC%96%B4%EB%93%9C%EB%AF%BC%EA%B9%8C%EC%A7%80?inst=f99991c8#curriculum