```mermaid
flowchart TD
    A([Start]) --> B[/Input length/]
    B --> C[/Input width/]
    C --> D[area = length × width]
    D --> E[/Display area/]
    E --> F([End])
```

```mermaid
flowchart TD
    A([Start]) --> B[/Input num/]
    B --> C{num MOD 2 = 0?}
    C -- Yes --> D[/Display "Even Number"/]
    C -- No --> E[/Display "Odd Number"/]
    D --> F([End])
    E --> F
```

```mermaid
flowchart TD
    A([Start]) --> B[/Input num1/]
    B --> C[/Input num2/]
    C --> D[/Input num3/]
    D --> E[average = (num1 + num2 + num3) / 3]
    E --> F[/Display average/]
    F --> G([End])
```