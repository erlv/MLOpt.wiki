# ARMv7a (ARM32)



# ARMv8 (AArch64)



# Neon


# big.LITTLE multicore
There are mainly 3 scheduling strategy for the big.LITTLE architecture.
* Simplest CLuster Migration Model
* Linaro's CPU Migration Software Model
* ARM's Global Task Scheduling Model
![big.LITTLE scheduling](http://img.deusm.com/eetimes/2013/08/1319148/100821_694267.jpg)

According to [Arm's Slide](http://samos-conference.com/Resources_Samos_Websites/Files_Repository_SAMOS/SAMOS_XII_Keynote_Goodacre.pdf), migrate from big to LITTLE takes 60-70ms, from LITTLE to big takes around 200ms.