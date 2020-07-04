Welcome to the RofikKernel_UGG_ugglite wiki!


RofikKernel_NEW

#Version 2.0

This kernel now rebased on  Xiaomi Ulysse non OC source

Device
_For  Redmi Note 5A UGG/UGGlite 

Rom
_and rom Build/Port rom Q (Pie not tested)

Features ( use Kernel manager apps like Smartpack,ex kernel to control)
Added
*Custom CPU GOVERNOR
-blu active


*Custom CPU HOTPLUG
-alucard
-autosmp
-bricked 
-intelliplug 
-mako 
-msmhotplug 
-msmsleeper 
-thunderplug 
-zendecision

GPU
- Andreno idler (for help andreno-tz save gpu power when idle)

Power
-add Power suspend (for deep sleep )

Input/Output
 _add FIOPS, MAPLE & ZEN I/O Scheduler

ZRAM
_Enable LZ4 algorithm support

LCD
_add lcd_notifier
_state notifier

Network
- Enable addtional TCP Congestion Algorithms : westwood , highspeed , bic, vegas
for best handling upload/download speed like westwood+

misc
inherit from ten4ugg( like doubletaptowake,storage bug fixed)
_add irda as module

Version 1
Overclock kernel based ghiffaryr v3 with bug storage fic applyed

Download
https://bit.ly/2D7iqMz

Known Bug
Double Tap to wake will make phone reboot because conflict with Powersuspend
to Fixed it install SmartpackKernelmanager and goto misc 
and set Powersuspend from "LCD" to "Hybrid"

How to flash
goto twrp > backup boot (recommended) > flash zip file > reboot 
enjoy

Source
https://github.com/rsoft3d/RofikKernel_UGG

Thanks
Allah S.W.T
****
@zqm64 @ghiffaryr @adislice @zainarbani 
features @arter97 for Adreno Idler
@faux123& @savoca 
@eng.stk @frap129  @Brandon Berhent @alucard_24 @Joe Maples 
@show-p1984 @flar2 @mrg666  varun.chitre15 
and all @commit not mention   & UGG/ugglite Telegram grup