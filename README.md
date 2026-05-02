# GRUB
# Включаем отображение меню GRUB
# Правим конфигурационный файл
ubuntuadmin@ubuntu01:~$ sudo nano /etc/default/grub
#GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=10
# Обновляем конфигурацию и перезагружаем
ubuntuadmin@ubuntu01:~$ sudo update-grub
Sourcing file `/etc/default/grub'
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-6.18.7-061807-generic
Found initrd image: /boot/initrd.img-6.18.7-061807-generic
Found linux image: /boot/vmlinuz-6.8.0-94-generic
Found initrd image: /boot/initrd.img-6.8.0-94-generic
Warning: os-prober will not be executed to detect other bootable partitions.
Systems on them will not be added to the GRUB boot configuration.
Check GRUB_DISABLE_OS_PROBER documentation entry.
Adding boot menu entry for UEFI Firmware Settings ...
done
ubuntuadmin@ubuntu01:~$ sudo reboot
# При загрузке появилось меню загрузчика
# Вход в систему без пароля
# При загрузке ВМ нажать e
# Способ 1
# В  конце строки, начинающейся с linux, добавляем init=/bin/bash и нажимаем ctrl+x, попадаем в систему при этом файловая система монтируется в режиме read-only, для монтирования в режиме Read-Write вводим команду mount -o remount,rw /
# Способ 2
# В  меню загрузчика выбрать ADvanced options, далее указываем recovry mode, получаем меню режима восстановления. В меню сначала включаем поддержку сети, для того чтобы ыайловая система перемонтировалась в режиме read/write. Далее выбираем пункт root. Если ранее был установлен пароль root, то его необходимо ввести. По умолчанию его нет.
# В этой консоли можно производить любые действия с системой.
# Установить систему с LVM, после чего переименовать VG
# Просмотрим список Volume Groupubuntuadmin@ubuntu01:~$ sudo vgs
[sudo] password for ubuntuadmin:
  VG        #PV #LV #SN Attr   VSize   VFree
  ubuntu-vg   1   1   0 wz--n- <48.00g 24.00g
# Переименование Volume Group
ubuntuadmin@ubuntu01:~$ sudo vgrename ubuntu-vg ubuntu-otos
  Volume group "ubuntu-vg" successfully renamed to "ubuntu-otos"
# Правим /boot/grub/grub.cfg. Везде меняем старое название на новое, дефис меняется на два дефиса. 
# Создаём постоянную символическую ссылку
ubuntuadmin@ubuntu01:~$ sudo ln -sf /dev/mapper/ubuntu--otus-ubuntu--lv /dev/mapper/ubuntu--vg-ubuntu--lv
ubuntuadmin@ubuntu01:~$ ls -la /dev/mapper/ubuntu--vg-ubuntu--lv
lrwxrwxrwx 1 root root 35 May  2 05:51 /dev/mapper/ubuntu--vg-ubuntu--lv -> /dev/mapper/ubuntu--otus-ubuntu--lv
# Обновляем initramfs
ubuntuadmin@ubuntu01:~$ sudo update-initramfs -u
update-initramfs: Generating /boot/initrd.img-6.18.7-061807-generic
# Перезагружаемся
# Система загрузилась успешно
ubuntuadmin@ubuntu01:~$ sudo vgs
[sudo] password for ubuntuadmin:
  VG          #PV #LV #SN Attr   VSize   VFree
  ubuntu-otus   1   1   0 wz--n- <48.00g 24.00g
