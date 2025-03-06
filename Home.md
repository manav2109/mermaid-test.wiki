```mermaid
graph LR
    A -- text --> B --> Stackoverflow -- msg --> myLabel2
    click Stackoverflow "https://stackoverflow.com/" "Some description when hovered" _blank
    click myLabel2 "https://stackoverflow.com/" "Some description when hovered"

<!-- classDiagram
    class MyCls {
        +attr : type
        +method()
    }

    class MyCls2 {
        +someField : string
    }

    class MyClsUseLink {
        +field1 : int
    }

gantt
    dateFormat HH:mm
    axisFormat %H:%M
    section Task Section
    Task A :taskA, 19:00, 5min
    Task B :taskB, after taskA, 5min
    Milestone : milestone, m1, 20:00, 0min -->
