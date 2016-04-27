# Impostazione volumi ISCSI su Thecus N8800PRO per TestBed OCP  
  
iSCSI (sta per "Internet SCSI") è un protocollo di comunicazione che permette di inviare comandi a dispositivi di memoria SCSI fisicamente collegati a server e/o altri dispositivi remoti (come ad esempio NAS o SAN). È un protocollo molto utilizzato in ambienti SAN poiché permette di consolidare l'archiviazione dei dati su dispositivi virtuali, collegati attraverso la rete, dando l'illusione di disporre localmente di un disco fisico che invece si trova in realtà su un dispositivo di storage remoto.  
     
Il concetto della tecnologia iSCSI e imitare in maniera virtuale quella fisica SCSI, che tramite un bus opportuno poteva mettere in contatto un device con delle periferiche.  
USB utilizza in maniera semplificata delle metodologie SCSI.  
      
A differenza del protocollo Fibre Channel consente l'impacchettamento su TCP/IP rendendo così possibile l'utilizzo dell'infrastruttura di rete esistente che rende di fatto possibile l'utilizzo su distanze maggiori.  
    
Il client utilizza quindi un driver, detto initiator, che consente di inviare all'host dove sono fisicamente ospitati i dischi, detto target, i comandi che consentono di leggere e scrivere il disco virtuale. L'initiator tipicamente si identifica tramite un codice alfanumerico, detto IQN (acronimo inglese di "iSCSI Qualified Name", in italiano "Nome Qualificato iSCSI") al quale può essere associata una policy di accesso basata sull'indirizzo IP mittente.  
  
## Creazione volumi su Thecus  
  
Per la creazione dei volumi ISCSI sul Thecus:    
1. connettersi all'interfaccia web, tramite una macchina della rete privata, all'indirizzo `192.168.1.100`  
2. Selezionare il menu "Archiviazione"->"Allocazione Spazio"    
3. Aggiungere un volume `target iSCSI` selezionando nome, dimensione e abilitando `Volume target iSCSI` (la scelta se utilizzare la password e opzionale)   
Il volume creato viene mostrato nella lista.  
  
## Installazione volumi target sulle macchine
  
Le informazioni riportate in seguito sono tratte principalmente da [server-world](http://www.server-world.info/en/note?os=CentOS_6&p=iscsi&f=2) e da [synonology](https://www.synology.com/en-us/knowledgebase/tutorials/518)  
    
Controllare innanzitutto di avere installato `iscsi initiator`  
`yum -y install iscsi-initiator-utils`  
  
Se si e' scelto di impostare `password` e `username` per il volume e' necessario editare  
`vi /etc/iscsi/iscsid.conf`    
nel seguente modo:  
```    
# line 53: uncomment    
node.session.auth.authmethod = CHAP    
# line 57,58: uncomment and set username and password which set on iSCSI Target    
node.session.auth.username =$username    
node.session.auth.password =$password    
```    
Procedere quindi con la ricerca del `target iSCSI`      
`iscsiadm -m discovery -t sendtargets -p $IP_TARGET_DEVICE`    
che rende una lista di volumi esportati dal device che fornisce lo storage.    

Confermare quindi l'avvenuta scoperta con   
`iscsiadm -m node -o show`    
che rende una lista molto lunga.    
  
A questo punto e' possibile procede attaccando il volume iSCSI alla macchina eseguendo il login sul volume:  
`iscsiadm -m node --targetname "$VOLUME_NAME" --portal "$IP_TARGET_DEVIDE:$PORT" --login`  
per esempio     
`iscsiadm -m node --targetname "iqn.2010--10.synology--iscsi:newvirtualdisk.1" --portal "192.168.0.227:3260" --login`    
    
NOTA: E' sufficiente anche solo il nome del volume, se non sussistono omonimia, senza specificare ip e porta:  
`iscsiadm -m node --targetname "iqn.2010--10.synology--iscsi:newvirtualdisk.1" --login`
  
A questo punto si ha a disposizione un volume vuoto, da formattare ecc ecc. E' possibile osservare l'aggiunta del volume per esempio facendo `fdisk`.