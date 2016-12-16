Welcome to the EscapeProject wiki!

1. If the src_image is too big, the program will crash

2. INTERFACE: <br>
class FiniteStateMachine {
   ...

          public int[] getState() {...}

    ...
   }

getState函数返回一个大小为5的int数组，其元素内容为

| Index         | Name          | Meaning |  
| ------------- |:------------- | :------- |
| 0             | roomNum       | 转移后的状态所对应的房间号       | 
| 1             | stateNum      | 转移后的状态所对应的状态号       |
| 2             | preRoomNum    | 转移前的房间号       |
| 3             | preStateNum   | 转移前的状态号       |
| 4             | preReact      | 转移的路径，奇数，对应返回的字符串       |

根据 0, 1 可以确定状态对应的画面/图片 <br>
根据 2, 3, 4 可以确定语音

3. 关于房间号索引的对应

| Index         | Place          |
| ------------- |:------------- |
| 1             | ROOM 1       | 
| 2             | ROOM 2      | 
| 3             | Corridor    | 
| 4             | ROOM 3   | 
| 5             | ROOM 4      | 
