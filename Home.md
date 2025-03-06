```mermaid
graph LR
A -- text --> B --> Stackoverflow -- msg --> myLabel2
click Stackoverflow "https://stackoverflow.com/" "some desc when mouse hover" _blank
click myLabel2 "https://stackoverflow.com/" "some desc when mouse hover"

```mermaid
classDiagram
    class myCls {
        attr type
        method()
    }
    click myCls call myFunc() "desc."

    class myCls2
    click myCls2 call myFunc('hello world') "desc."

    class myClsUseLink {
        +field1
    }
    link myClsUseLink "https://www.github.com" "This is a link"
