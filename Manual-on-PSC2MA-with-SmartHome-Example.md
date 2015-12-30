# Welcome to the PSC2MA wiki!


## Manual on PSC2MA with SmartHome Example               
This manual is about how to use the     PSC2MA tool we have developed to automatically generate Multi-Valued monitors for OSGi applications. We are going to show you step by step on how to     generate a Multi-Valued Automata basied on the .psc file you have designed, and to generate the AOP codes with the Multi-Valued Automata created before. The manual is structured as follows : step 1 to step 5 describe how to draw a .psc file; step 3 is the operation to generate Multi-Valued Automata; step 4 transforms the Multi-Valued Automata into AspectJ codes.
### Step1:New a project file

Let’s open the application and create a new project to save the .psc file, here we use the name SmartHome. Then, create a .psc file named 'SmartHome' in the project SmartHome.  

![ Figure 1 new a application](http://i4.tietuku.com/0fc9b4509222361d.png)

![ Figure 2 new a psc file named SmartHome](http://i4.tietuku.com/537b1fd81c5a88a7.png)
### Step2:Draw the bundles
Design the .psc file as you expect  by drawing the properties of the system in the edit window.Construct all the bundles of the system, then choose the System Lifeline (Enviornment Lifeline) to rename them.

![ Figure 3 draw the bundles with lifeline](http://i4.tietuku.com/369b52cbb814a1f3.png)
### Step3:Connect the bundles with messages
Use the messages exchanged between bundles to connect each other.Here we take the first message from Air to SensorOfPM25 for instance.You can choose the message type : enviroment or system. Then click on the source lifeline(Air) and the target lifeline(SensorOfPM25) to complete a message.

![ Figure 4 connect bundles with messages](http://i4.tietuku.com/237f83f7acb0349b.png)

Next, select the message line you have constructed and complete the message information in the properties view(the content of Para should be separated by ";"). On the top of the view is sending method of this message , after that is the receiving method of the receive bundle. This receiving bundle is a html page , consequently the receiving method is empty. The information you have set will be synchronously displayed in the edit view. 

![ Figure 5 properties of the message](http://i4.tietuku.com/9e9a243ec4df85b8.png)

Repeat the flow mentioned above you can finish the deployment of properties of the system.


### Step4:Add constrains to message
In this step, you can add specific constrains to the message which should be confined strictly. Choose the suitable constraint tool, then click on the target message and fill the form pop up.(the blank constraint and reset is for future use)

![ Figure 6 set contraint for message](http://i4.tietuku.com/f1d932b829f39086.png)


![ Figure 7 messages with contrains](http://i4.tietuku.com/a374ea9273c02b7c.png)

### Step5:Complete PSC specification by adding operators 
In this step, you can add operators to a set of specific messages. Choose the operator tool and complete the form of pop above.

![ Figure 8 set operator for message](http://i4.tietuku.com/58a814f8c845fe6b.png)

![ Figure 9 messages of the whole system](http://i4.tietuku.com/56f0fdfc991e847c.png)

After that you can see operator symbol in the view, then resize and drag to suitable position according to your requirements.

### Step6:Generate Multi-Valued Automata
Before you transform your .psc file into Multi-Valued Automata, the save operation is necessary (crtl +s or the save button on toolbar). Then you can choose the menu Transfer (T) on the menu bar and select the selection called ‘PSC to Multi-Valued Automata’. Finally the results will be displayed in the Multi-Valued Automata view, simultaneously the time of this process took show in the console view.

![ Figure 10 the final psc and the Multi-Valued Automata of the SmartHome](http://i4.tietuku.com/536c2e5afff6f698.png)


![ Figure 11 part of the whole Multi-Valued Automata of the SmartHome](http://i4.tietuku.com/6e85675b11d072cd.png)
### Step7:Generate the Aop codes
Finally, we will transform the Multi-Valued Automata into our AOP codes. By the way, the given Multi-Valued Automata is able to directly transfer to AOP codes rather than have to start from drawing the psc step by step. This operator is like the operator transforming psc to Multi-Valued Automata. Choosing the menu Transfer (T) on the menu bar and select the selection called ‘MA to AOP’. The results will exhaust in console where ever display the time taken by geting Multi-Valued Automata from PSC. 

![ Figure 12 generate AOP](http://i4.tietuku.com/ddf65fc22ad853eb.png)

As mentioned in our paper the generated AOP codes need some artificial modification such as importing packages and some transportation of code is inevitable. (we are still working on improving the automation of our tool). Finally , we can weave our monitor with the SmartHome system. The result is in accordance with our expectation.

![ Figure 13 java aop code](http://i4.tietuku.com/d54f976b4a1a6dce.png)

What we want to explain is that the repeat printing of ‘s0’ is artificial. We make the main thread of server sleep for three seconds to show you that if it was stay in a infinite controllable state, before the expected message was changed the monitor will print the state once per second. Actually, this is the final result of whole querying flow, in querying process once any bundle is called or join the interaction the monitor of which will print its real time state right now. This result is the normal process of system. Of course, our monitor is able to capture the unexpected situation like some violation behaviors of system also.

![ Figure 14 runtime code](http://i4.tietuku.com/b223d297ee7085d0.png)

#### The whole Multi-Valued Automata of SmartHome
```
s0(EnvironmentInfiniteControlableState)[
!Air:pm25Update:SensorOfPM25(;) --> s0(EnvironmentInfiniteControlableState)
Air:pm25Update:SensorOfPM25(;) --> s1(SystemFiniteControlableState)
]

s1(SystemFiniteControlableState)[
!SensorOfPM25:pm25Warning:ControllerOfWindows(;) --> s1(SystemFiniteControlableState)
SensorOfPM25:pm25Warning:ControllerOfWindows(;) --> s2(SystemFiniteControlableState)
]

s2(SystemFiniteControlableState)[
!ControllerOfWindows:closeWindows:Windows(;)(step <= Max) --> s2(SystemFiniteControlableState)
!ControllerOfWindows:closeWindows:Windows(;)(step > Max) --> s3(Violation)
ControllerOfWindows:closeWindows:Windows(;) --> s4(SystemFiniteControlableState)
]

s4(SystemFiniteControlableState)[
!Windows:closeWindowsRight:ControllerOfWindows(;)(step <= Max) --> s4(SystemFiniteControlableState)
!Windows:closeWindowsRight:ControllerOfWindows(;)(step > Max) --> s5(Violation)
Windows:closeWindowsRight:ControllerOfWindows(;) --> s6(SystemFiniteControlableState)
]

s6(SystemFiniteControlableState)or(EnvironmentFiniteControlableState)[
!User:userCloseWindows:Windows(;)&C1 --> s6(SystemFiniteControlableState)
!C1||!User:userCloseWindows:Windows(;) --> s7(Violation)
User:userCloseWindows:Windows(;) --> s8(SystemFiniteControlableState)
]

s4(SystemFiniteControlableState)[
!Windows:closeWindowsFail:ControllerOfWindows(;)(step <= Max) --> s4(SystemFiniteControlableState)
!Windows:closeWindowsFail:ControllerOfWindows(;)(step > Max) --> s9(Violation)
Windows:closeWindowsFail:ControllerOfWindows(;) --> s10(SystemFiniteControlableState)
]

s10(SystemFiniteControlableState)[
!ControllerOfWindows:signalUserCloseWindows:User(;)(step <= Max) --> s10(SystemFiniteControlableState)
!ControllerOfWindows:signalUserCloseWindows:User(;)(step > Max) --> s11(Violation)
ControllerOfWindows:signalUserCloseWindows:User(;) --> s12(EnvironmentFiniteControlableState)
]
```
#### The whole AOP of SensorOfPM25
```java
public aspect SensorOfPM25Aspect {
       String time = null ;
       
        pointcut pmAspect():
               call (void SensorOfPM25.pm25Warning());
        before () :pmAspect(){
              time = Calendar.getInstance().getTime().toString()+ ": " ;
              System.out.println(time + "Bundle SensorOfPM25 got the Message " );
              System.out.println(time + "Bundle SensorOfPM25 is in the state of s1(SystemFiniteControlableState)");
       }
        after () :pmAspect(){
              time = Calendar.getInstance().getTime().toString()+ ": " ;
              System.out.println(time + "pm25Warning:SensorOfPM25 ---> ControllerOfWindows");
       }
}
```
#### The whole AOP of ControllerOfWindows
```java
public aspect ControllerOfWindowsAspect {

       String time = null ;
        pointcut windows():
               call (void ControllerOfWindows.closeWindows());
       
        before () :windows(){
              time = Calendar.getInstance().getTime().toString()+ ": " ;
              System. out .println(time + "Bundle ControllerOfWindows got the Message ");
              System. out .println(time + "Bundle ControllerOfWindows is in the state of s2(SystemFiniteControlableState)");
       }
        after () :windows(){
              time = Calendar.getInstance().getTime().toString()+ ": " ;
              System. out .println(time + "closeWindows:ControllerOfWindows ---> Windows");
       }
       
        pointcut signalUser():
               call (void ControllerOfWindows.signalUserCloseWindows());
        before () :signalUser(){
              time = Calendar.getInstance().getTime().toString()+ ": " ;
              System. out .println(time + "Bundle ControllerOfWindows got the Message ");
              System. out .println(time + "Bundle ControllerOfWindows is in the state of s6(SystemFiniteControlableState)");
       }
        before () :signalUser(){
              time = Calendar.getInstance().getTime().toString()+ ": " ;
              System. out .println(time + "Bundle ControllerOfWindows got the Message ");
              System. out .println(time + "Bundle ControllerOfWindows is in the state of s10(SystemFiniteControlableState)");
       }
        after () :signalUser(){
              time = Calendar.getInstance().getTime().toString()+ ": " ;
              System. out .println(time + "signalUserCloseWindows:ControllerOfWindows ---> User" );
       }
}
```
#### An example monitoring result
```
SYSTEM:    PM2.5 exceeds the threshold
Wed Dec 30 12:54:30 CST 2015: Bundle SensorOfPM25 got the Message 
Wed Dec 30 12:54:30 CST 2015: Bundle SensorOfPM25 is in the state of s1(SystemFiniteControlableState)
SYSTEM:    Warning!!!!!!
SYSTEM:    Will open air purifier
SYSTEM:    air purifier is opening
SYSTEM:    Open air purifier Successfully
Wed Dec 30 12:54:30 CST 2015: pm25Warning:SensorOfPM25 ---> ControllerOfWindows
SYSTEM:    PM2.5 exceeds the threshold
Wed Dec 30 12:54:31 CST 2015: Bundle SensorOfPM25 got the Message 
Wed Dec 30 12:54:31 CST 2015: Bundle SensorOfPM25 is in the state of s1(SystemFiniteControlableState)
SYSTEM:    Warning!!!
Wed Dec 30 12:54:31 CST 2015: Bundle ControllerOfWindows got the Message 
Wed Dec 30 12:54:31 CST 2015: Bundle ControllerOfWindows is in the state of s2(SystemFiniteControlableState)
SYSTEM:    Will close windows
SYSTEM:    windows is closeing
SYSTEM:    Close windows Successfully
Wed Dec 30 12:54:31 CST 2015: closeWindows:ControllerOfWindows ---> Windows
Wed Dec 30 12:54:31 CST 2015: pm25Warning:SensorOfPM25 ---> ControllerOfWindows
SYSTEM:    PM2.5 exceeds the threshold
Wed Dec 30 12:54:32 CST 2015: Bundle SensorOfPM25 got the Message 
Wed Dec 30 12:54:32 CST 2015: Bundle SensorOfPM25 is in the state of s1(SystemFiniteControlableState)
SYSTEM:    Warning!!!!!!
SYSTEM:    Will open air purifier
SYSTEM:    air purifier is opening
SYSTEM:    Open air purifier Successfully
Wed Dec 30 12:54:32 CST 2015: pm25Warning:SensorOfPM25 ---> ControllerOfWindows
SYSTEM:    PM2.5 exceeds the threshold
Wed Dec 30 12:54:33 CST 2015: Bundle SensorOfPM25 got the Message 
Wed Dec 30 12:54:33 CST 2015: Bundle SensorOfPM25 is in the state of s1(SystemFiniteControlableState)
SYSTEM:    Warning!!!!!!
SYSTEM:    Will open air purifier
SYSTEM:    air purifier is opening
SYSTEM:    Open air purifier Successfully
Wed Dec 30 12:54:33 CST 2015: pm25Warning:SensorOfPM25 ---> ControllerOfWindows
SYSTEM:    PM2.5 exceeds the threshold
Wed Dec 30 12:54:36 CST 2015: Bundle SensorOfPM25 got the Message 
Wed Dec 30 12:54:36 CST 2015: Bundle SensorOfPM25 is in the state of s1(SystemFiniteControlableState)
SYSTEM:    Warning!!!!!!
SYSTEM:    Will open air purifier
SYSTEM:    air purifier is opening
SYSTEM:    Open air purifier Successfully
Wed Dec 30 12:54:36 CST 2015: pm25Warning:SensorOfPM25 ---> ControllerOfWindows
SYSTEM:    PM2.5 exceeds the threshold
Wed Dec 30 12:54:38 CST 2015: Bundle SensorOfPM25 got the Message 
Wed Dec 30 12:54:38 CST 2015: Bundle SensorOfPM25 is in the state of s1(SystemFiniteControlableState)
SYSTEM:    Warning!!!!!!
SYSTEM:    Will open air purifier
SYSTEM:    air purifier is opening
SYSTEM:    Open air purifier failly
SYSTEM:    signal user to open air purifier!!
SYSTEM:    windows is closeing
Wed Dec 30 12:54:38 CST 2015: pm25Warning:SensorOfPM25 ---> ControllerOfWindows
```

#### Principal Contributors
Pengcheng Zhang, Associate Professor, pchzhang@hhu.edu.cn