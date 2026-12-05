# Zabbix Monitoring Template for OpenText eDirectory & Identity Manager

A Zabbix template designed to monitor **OpenText eDirectory** and **OpenText Identity Manager (IDM)**.

Monitoring is performed by querying the `cn=monitor` object via **LDAP search**. To collect and expose these metrics to the Zabbix Server, this solution relies on Zabbix Agent **UserParameters**, which must be deployed and configured on each target server.

Most of the template items are dependant of the item `Get eDirectory monitoring informations`. This master item preprocess the LDAP query and convert it to a JSON object that all the dependant items consult from.

## Monitored Products, Metrics & Components

This repository has templates for the following Opentext products:

- eDirectory and Identity Manager

---

### eDirectory and Identity Manager

This template covers core health, directory state, security certificates, and service availability metrics across eDirectory and Identity Manager, including:

- **DIB:** Tracks the DIB informations like: current transaction id, DIB Size, .
- **eDirectory Metrics:** Monitors eDirectory metrics and services like: Agent, DHOST, DClient, LDAP, Record Manager, ndsd service, identity console service.
- **IDM metrics:** Monitors the IDM metrics like: DriverSet status, drivers Status, drivers cache, JVM Statistics, engine version.
- **LDAPS certificates:** Tracks LDAPS certificate status and expiration details to prevent authentication or encrypted transport disruptions.

Most of the available information contained in `cn=monitor` are monitored by this template, but not all of them.
If you want include other information to the template consider checking the preprocessing script.

---

## Prerequisites

- Zabbix Server & Zabbix Agent2 installed and configured.
- OpenLDAP client utilities (`ldapsearch`) installed on the monitored hosts.
- Service user with read access to the `cn=monitor` object in eDirectory.
- Ansible (for automated agent deployment).

---

## 1. Configuring Zabbix Agent UserParameters

Since the metrics are gathered locally via LDAP queries executed by the agent, the `UserParameter` definitions must be deployed to every monitored host.

The UserParameter configuration relies in the following LDAP query

```bash
LDAPTLS_REQCERT=allow ldapsearch -x -H "ldaps://localhost:636" -b cn=monitor -D <USER_DN> -w <USER_PWD> "(cn=*)"
```

**Observation:** You may need to adjust your LDAP query depending on the certificate settings in your environment.

### Manual configuration

For configure the UserParameters manually, you have to create a configuration file in the folder `/etc/zabbix/zabbix_agent2.d/`
For this execute the following commands:

```bash
cd /etc/zabbix/zabbix_agent2.d/
touch edirectory-monitoring.conf
```

The content of this configuration file consists in the following line:

```bash
UserParameter=edirectory.monitor.discovery[*],LDAPTLS_REQCERT=allow ldapsearch -x -H "ldaps://localhost:636" -b cn=monitor -D $1 -w $2 "(cn=*)"
```

The parameters `<USER_DN>` and `<USER_PWD>` will be passed dynamically through `$1` and `$2` accordingly with the defined template macros `EDIR.MONITORING.USR` and `EDIR.MONITORING.PWD`.

### Automating configuration

You can automate this process using the Ansible playbook available in this repository.
For this adjust the `inventory.ini` file inside `ansible` folder with the target servers you want to monitor.

After adjust the `inventory.ini` file just execute the following ansible command:

```bash
git clone https://github.com/lspaulucio/edirectory-monitoring-zabbix.git
cd edirectory-monitoring-zabbix/ansible
# Remember to edit the inventory.ini file to include the target hosts

# Use this command first to check if is everything right
ansible-playbook -i inventory.ini configure_edirectory_monitoring_zabbix.yml --check

# Run this command to execute the playbook on the target servers
ansible-playbook -i inventory.ini configure_edirectory_monitoring_zabbix.yml

```

## 2. Importing the Template and Configuring Macros

Once the UserParameters are active on the target hosts, import the template into Zabbix and configure the environment-specific macros.

### Importing the Template

- Log in to the Zabbix Web Interface.
- Navigate to Data collection > Templates.
- Click Import in the top-right corner.
- Select the template file (zbx_opentext_edirectory_idm.json) from this repository and click Import.

<img width="1910" height="360" alt="image" src="https://github.com/user-attachments/assets/1fd59be8-a0ec-4788-bc4c-a6fa8de75b33" />
<img width="1917" height="305" alt="image" src="https://github.com/user-attachments/assets/d43d9205-5f6e-4e1b-8812-019f557d9b04" />
<img width="1913" height="808" alt="image" src="https://github.com/user-attachments/assets/4bd841d6-21de-41a4-af9e-83146b8028fa" />

- Include the template to your monitored hosts.
  <img width="1485" height="717" alt="image" src="https://github.com/user-attachments/assets/2b3275f7-86c4-483f-9ae8-2653a6006e28" />

### Adjusting Macros

After linking the template to your monitored hosts, navigate to the host (or template) Macros tab and adjust the following values to match your environment:
| Macro | Value | Description |
| --- | --- | --- |
| **EDIR.MONITORING.USR\*** | cn=monitoringUser,ou=orgunit,o=org | LDAP service user with permission to object `cn=monitor` |
| **EDIR.MONITORING.PWD\*** | mypassword | LDAP service user password |
| OPENTEXT.LDAP.PORT | 389 | LDAP port |
| OPENTEXT.LDAPS.PORT | 636 | LDAPS port |
| OPENTEXT.NCP.PORT | 524 | NCP port |
| OPENTEXT.NDSD.SERVICE | ndsd.service | ndsd service name |
| OPENTEXT.NETIQ.IDENTITYCONSOLE.SERVICE | identity-console.service | Identity Console service name |
| CERT.EXPIRY.WARN | 15 | Number of days in advance to trigger an critical alert |
| CERT.EXPIRY.HIGH | 45 | number of days in advance to trigger an warning alert |
| TRANSACTION_ID:CRITICAL | 4026531840 | Transaction ID critical limit |
| TRANSACTION_ID:CRITICAL85 | 3422552064 | 85% of Transaction ID Maximum |
| TRANSACTION_ID:CRITICAL90 | 3623878656 | 90% of Transaction ID Maximum |
| TRANSACTION_ID:MAX | 4294959104 | Transaction ID maximum limit |

- To see the template starting to work you **have** to configure the **EDIR.MONITORING.USR** and **EDIR.MONITORING.PWD** macro in the template (or host).
  <img width="1912" height="794" alt="image" src="https://github.com/user-attachments/assets/33852535-dad8-4f0b-844b-08f9fddfa69f" />

## Template Working
<img width="1537" height="773" alt="image" src="https://github.com/user-attachments/assets/413416e0-84b4-44f0-bb35-85910d237bfb" />
<img width="1560" height="136" alt="image" src="https://github.com/user-attachments/assets/91b5a39a-befe-41d0-ba40-4e0ce49bf3c3" />
<img width="1526" height="93" alt="image" src="https://github.com/user-attachments/assets/58f8be16-58d4-4693-889f-b5232ddb4330" />
<img width="1614" height="219" alt="image" src="https://github.com/user-attachments/assets/e56960db-0ebe-45c6-af82-89991e620c04" />
<img width="1574" height="619" alt="image" src="https://github.com/user-attachments/assets/b83a849c-2590-4687-8bc2-852466d32c67" />



## 3. Preprocessing script

The preprocessing script can be found in the item `Get eDirectory monitoring informations`.

1. Go to preprocessing tab.
2. Click on the pencil at the right of step 2.

<img width="1049" height="302" alt="image" src="https://github.com/user-attachments/assets/302f21ce-50bb-454d-a6f9-76072b3a5113" />

# Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page or submit a pull request.
