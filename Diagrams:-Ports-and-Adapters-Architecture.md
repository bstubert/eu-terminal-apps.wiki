## System Context of HMI Application

```mermaid

C4Context
    title System Context of HMI Application
    
    Person(operator, "Operator")
    System(hmi, "HMI")
    System(machine, "Machine")

    Rel(operator, hmi, "Uses")
    Rel(hmi, machine, "Sends/receives")
```