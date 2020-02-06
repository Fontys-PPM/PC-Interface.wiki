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

## Observing the source code

## Sending a command

```C++
void tcpThread::sendCommand(const QString &hostName, quint16 port, QString msg)
{

    QMutexLocker locker(&mutex);
    this->hostName = hostName;
    this->port = port;
    this->Msg = msg;

    if (!isRunning())
        start();
    else
        cond.wakeOne();
}

```



### Send receive routine 

```C++
void tcpThread::run()
{
    mutex.lock();
    QString cmdMsg = Msg;
    QString serverName = hostName;
    quint16 serverPort = port;
    mutex.unlock();
```
Here the global variables are locked to prevent other threads from accesing them

```C++
    while (!quit) {

        const int Timeout = 5 * 1000;

        QTcpSocket socket;
        socket.connectToHost(serverName, serverPort);


        if (!socket.waitForConnected(Timeout)) {
            emit error(socket.error(), socket.errorString());
            return;
        }
```
A connection is created with the specified Host and port

```C++

        QDataStream in(&socket);
        in.setVersion(QDataStream::Qt_4_0);

        QString plcAck;
        QString response = "Send: ";
        response = response + cmdMsg + "\n";

        std::string str = cmdMsg.toStdString();
        const char* p = str.c_str();

        socket.write(p);
        socket.waitForBytesWritten(1000);
```
Send the command over the TCP/IP port

```C++

        socket.waitForReadyRead(3000);

        if(socket.bytesAvailable() > 0)
        {
            QByteArray byteArray = socket.readAll();
            qDebug() << byteArray;

            QString result = QString::fromStdString(byteArray.toStdString());
            response = response + "Response: " + result;
        }
```
Catch the response from the PLC

```C++
        mutex.lock();


        emit newFortune(response);
```
Trigger the signal to the GUI thread with a response

```C++
        cond.wait(&mutex);
        cmdMsg = Msg;
        serverName = hostName;
        serverPort = port;
        mutex.unlock();
    }

}

Unlock the variables

```