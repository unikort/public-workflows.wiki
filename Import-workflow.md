**Repository** -> **Actions** -> **New workflow**

Найти соответствующий workflow в разделе **By \*your_organization_name\***\
-> **Configure** -> **Commit changes**

<img width="573" height="220" alt="image" src="https://github.com/user-attachments/assets/511c9c46-f83d-4908-98bb-67c39d0bd498" />

Если пайплайн предполагается запускать из разных веток (`master`/`dev`) - нужно **импортировать пайплайн в каждую ветку** отдельно (ветка меняется в менюшке слева):

<img width="881" height="386" alt="image" src="https://github.com/user-attachments/assets/6425cddd-751e-4bf2-9411-bb8faca8b482" />

> [!NOTE]
> Импортируемые пайплайны - это минимально необходимые Workflows для вызова больших Reusable Workflows. Они состоят только из инпута переменных и вызова основного Reusable Workflow, так что в них редко что-то меняется. Но если меняется - **нужно удалить старый пайплайн и заново импортировать его таким же образом во все ветки, откуда он будет использоваться.**

> Workflow Templates заранее должны быть добавлены администратором организации в соответствии с [инструкцией](For-Ops-engineers).