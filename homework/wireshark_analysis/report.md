**Юрий Большаков · РПО 25/1** · Пример работы из [репозитория Владислава Гаврилова](https://github.com/VMGavrilov/computer_networks/tree/main/homework/wireshark_analysis)

# Анализ трафика

В кадре Ethernet II сначала идут MAC-адреса получателя и отправителя, затем поле EtherType. Например, значение 0x0800 указывает на IPv4.

![Кадр Ethernet](screens/ethernet_packet_capture.png)
