la configurazione attuale prevede due external network (openstack style) e due router in ogni tenant
Le reti external sono:

- una (193.205) permette alle VM nei tenant di raggiungere il mondo esterno, fare yum update ecc ecc. Possono essere assegnati IP floating tramite cui la macchina puo' essere raggiunta dall'esterno.
- l'altra e' pubblica secondo OS ma privata a tutti gli effetti (172.16). Questa rete permette di mettere tutti i tenant in comunicazione con un tenant core ove risiedono i servizi quali zabbix pur mantenendo la separazione tra i tenant. In questo modo i servizi core possono avere un IP floating sulla 172.16 come se fosse pubblica, sono quindi visibili da tutti i tenant, ma rimangono non esposti e non si usano IP effettivamente pubblici.

Per far si che il traffico diretto "normale" venga diretto verso la 193.205 e il traffico "zabbix" venga diretto verso la 172.16 in ogni tenant vanno creati due router

![reti](https://github.com/marcosaletta/Openstack-Torino-Juno/blob/master/Network%20Topology%20-%20OpenStack%20Dashboard.png)

Il primo router (`demo22ext`) e' attaccato all'indirizzo IP della rete tenat che fa da default gateway, tutto il traffico sara' quindi di norma fatto passare in quella direzione.
Il secondo (`demo22man`) e' invece su un indirizzo diverso (il .3 siccome .1 e il default gateway e .2 e' il dhcp).
Bisogna quindi impostare su ogni macchina del tenant una regola di routing che lo definisca come percorso per il traffico verso il tenant core:
`sudo route add -net 172.16.1.0 netmask 255.255.255.0 gw 10.10.50.3` 

I file [l3_agent](https://github.com/marcosaletta/Openstack-Torino-Juno/blob/master/l3_agent.ini) e [ml2_conf](https://github.com/marcosaletta/Openstack-Torino-Juno/blob/master/ml2_conf.ini) sono quelli con i campi piu' importanti per l'implementazione della architettura a doppia rete external.
Nello specifico bisogna fare attenzione a:
```
[ml2_type_flat]
# (ListOpt) List of physical_network names with which flat networks
# can be created. Use * to allow flat networks with arbitrary
# physical_network names.
#
flat_networks = external,management
```
e a 
```
[ovs]
local_ip = 192.168.1.72
network_vlan_ranges = external,management
enable_tunneling = True
bridge_mappings = external:br-ex,management:br-man

[agent]
tunnel_types = gre
```
nel file di ml2, mentre nel file l3:
```
# When external_network_bridge is set, each L3 agent can be associated
# with no more than one external network. This value should be set to the UUID
# of that external network. To allow L3 agent support multiple external
# networks, both the external_network_bridge and gateway_external_network_id
# must be left empty.
gateway_external_network_id =
```
ovvero lasciare libero il campo `gateway_external_network_id =` come anche indicato dalla descrizione.





     