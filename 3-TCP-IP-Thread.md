# TCP/IP Thread
This class allows asynchronous interaction with the PLC without interupting the main UI Thread.

## introduction to multithreading
Threading can be useful in a single-processor system by allowing the main execution thread to be responsive to user input, while the additional worker thread can execute long-running tasks that do not need user intervention in the background. Threading in a multiprocessor system results in true concurrent execution of threads across multiple processors and is therefore faster. However, it requires more careful programming to avoid non-intuitive behavior such as racing conditions, deadlocks, etc.

<p align="center">
<img src="images/3/multithread.gif">
</p>

## The code

> The code is derived from the QT Toolkit


 ```C++
#ifndef TCPTHREAD_H
#define TCPTHREAD_H


#include <QThread>
#include <QMutex>
#include <QWaitCondition>

class tcpThread : public QThread
{
    Q_OBJECT

public:
    tcpThread(QObject *parent = 0);
    ~tcpThread();
```
Create the class and constructer / destructor

```c++
    void sendCommand(const QString &hostName, quint16 port, QString msg);
```
Sends a `command` to the `host` at a `port`

```c++
    void run() override;
```
The main loop that the tread runs

```c++
signals:
    void newFortune(const QString &fortune);
    void error(int socketError, const QString &message);
```
Signals that the tread can trigger in order to interupt the GUI thread

> Code snippet from the GUI Source:
>```C++
> //connect the tcp/ip thread to the showReponse slot 
>connect(&thread, SIGNAL(newFortune(QString)), this, 
>       SLOT(showResponse(QString)));
>```
>Here, in the initializer, it links the signal to a function in the main thread
>
>```C++
>void MainWindow::showResponse(const QString &nextFortune) //Handles responses from the TCP/IP Thread
>{
>    //append the received ACK from the PLC
>    ui->lbl_debugConsole->appendPlainText(nextFortune);
>}
>```
>Above shows the handling function in the GUI Source



```C++
private:
    QString hostName, Msg;
    quint16 port;
    QMutex mutex;
    QWaitCondition cond;
    bool quit;
};

#endif
```

And the variables used by the thread.