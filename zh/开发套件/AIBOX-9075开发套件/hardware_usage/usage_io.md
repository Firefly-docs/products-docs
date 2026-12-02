# IO 使用

AIBOX-9075-KIT 引出 6 路 IO 输入（IO in）与 6 路 IO 输出（IO out）。

## IN [step]

### 硬件接法
<img alt="" src="../../../../qcom_img/AIBOX-9075-KIT/io_in.png" width="360">
INx 其中 x 是 IO_IN 的 1, 2, 3, 4, 5, 6; IN_COMx 其中 x 是 IO_IN 的 C1, C2, C3, C4, C5, C6。
INx 可以使用外部电源加限流电阻驱动该引脚，也可以使用外部GPIO驱动。注意电流大小。

### 软件使用
|名称|GPIO 编号|
|---|---|
|IO_IN 1| 675|
|IO_IN 2| 682|
|IO_IN 3| 680|
|IO_IN 4| 681|
|IO_IN 5| 690|
|IO_IN 6| 688|

比如要操作 `IO_IN 1` (GPIO 编号为 675)， 以 root 用户运行

```
echo 675 > /sys/class/gpio/export
cd /sys/class/gpio/gpio675
echo in > direction
cat value
```

## OUT [step]

### 硬件接法
<img alt="" src="../../../../qcom_img/AIBOX-9075-KIT/io_out.png" width="360">
OUTx 其中 x 是 IO_OUT 的 1, 2, 3, 4, 5, 6; OUT_COMx 其中 x 是 IO_OUT 的 C1, C2, C3, C4, C5, C6。

### 软件使用
|名称|GPIO 编号|
|---|---|
|IO_OUT 1| 686|
|IO_OUT 2| 692|
|IO_OUT 3| 694|
|IO_OUT 4| 696|
|IO_OUT 5| 678|
|IO_OUT 6| 679|

比如要操作 `IO_OUT 1` (GPIO 编号为 686)，以 root 用户运行

```
echo 686 > /sys/class/gpio/export
cd /sys/class/gpio/gpio686
echo out > direction
echo 0 > value
echo 1 > value
```