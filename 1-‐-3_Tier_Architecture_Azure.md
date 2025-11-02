# Azure 3-Tier Architecture — App Gateway + App VM + Database

**Goal:** Deploy a production-style **3-tier** app on Azure with **Application Gateway (L7) in Gateway tier**, a **Linux App VM** hosting a simple Flask app in the App tier, and a **database** in the DB tier (choose **Azure Database for PostgreSQL Flexible Server**). Validate end-to-end traffic through App Gateway → App VM → DB.

---

## **Existing Architecture (OCI)**   **About to be migrated Architecture (OCI)**

<img width="399" height="310" alt="Azure_3_Tier_3_Tier_Architecture_99" src="https://github.com/user-attachments/assets/133bfb93-6152-4215-aedc-14dcf725b2e7" />

---

## **Source(OCI) vs Destination(Azure) Network Details**

| Layer | Resource Type | Source (OCI) | Destination (Azure) | Address Space / CIDR | Purpose / Notes |
|--------|----------------|---------------|----------------------|----------------------|-----------------|
| Hub | Hub Network | Hub VCN | Hub VNet | OCI: 10.0.0.0/16 → Azure: 172.16.0.0/16 | Centralized services (Bastion, Firewall/NVA, ER/GC gateway) and routing hub |
| Spoke | Spoke Network | Spoke VCN | Spoke VNet | OCI: 10.1.0.0/16 → Azure: 172.17.0.0/16 | App landing zone with Web/App/DB tiers; peered to Hub |

| Tier | Source (OCI) Subnet | CIDR (OCI) | Internet Exposure | Destination (Azure) Subnet | CIDR (Azure) | Internet Exposure | Notes |
|------|----------------------|-------------|-------------------|-----------------------------|---------------|-------------------|-------|
| Web | Web Subnet | 10.1.1.0/24 | Public (via Internet Gateway) | Web Subnet (Spoke) | 172.17.1.0/24 | Public (via Application Gateway with Public IP) | Remove separate “AppGateway tier”; place App Gateway in Web subnet |
| App | App Subnet | 10.1.2.0/24 | Private | App Subnet (Spoke) | 172.17.2.0/24 | Private | Host App VMs/AKS; restrict inbound via NSG; egress via Hub NAT/Firewall if used |
| DB | DB Subnet | 10.1.3.0/24 | Private | DB Subnet (Spoke) | 172.17.3.0/24 | Private | Managed DB/DB VMs; tight NSG rules; no direct Internet |


---

## **What is the destination Azure architecture?**

Our **target architecture on Azure** mirrors the OCI 3-Tier layout with Azure specifics (notably a **dedicated subnet** for Application Gateway):

- **Spoke VNet:** `172.16.0.0/16`  
- **Spoke_Web_Subnet:** `172.16.1.0/24` — optional WebVM  
- **Spoke_App_Subnet:** `172.16.2.0/24` — private AppVM  
- **Spoke_DB_Subnet:** `172.16.3.0/24` — delegated/private endpoint for Oracle Autonomous DB  
- **AppGatewaySubnet:** `172.16.10.0/24` — dedicated subnet for Application Gateway (required)

**Traffic flow:**  
Application Gateway → AppVM (App Subnet) → Autonomous DB (DB Subnet)

---

## **OCI vs Azure Services Mapping**

Maintain a simple **Excel or table** to track service mapping and progress:

| **OCI Service**               | **Azure Equivalent**                 | **Configured in this Lab?** |
|------------------------------|--------------------------------------|-----------------------------|
| VCN                          | Virtual Network (VNet)               | ✅ Yes                      |
| Subnets (Web/App/DB)         | Subnets (Web/App/DB)                 | ✅ Yes                      |
| Internet Gateway             | Public IP + Application Gateway      | ✅ Yes                      |
| Route Table                  | UDR (User Defined Route)             | ⏳ Optional                 |
| NSG                          | NSG                                  | ✅ Yes                      |
| Compute Instance (WebVM)     | WebVM                                 | ✅ Yes                      |
| Custom Image / Clone         | Managed Image → AppVM                | ✅ Yes                      |
| Load Balancer                | Application Gateway (L7)             | ✅ Yes                      |
| Autonomous Database          | Due to Cost, utilizing native services in Azure        | ✅ Yes                |
| Bastion / Jump Host          | Azure Bastion / SSH hop via WebVM    | Optional                    |

⚠️ The **OCI side will typically have more services** initially; the Azure mapping will gradually fill as the lab progresses. This gives a clear **“source vs implemented”** snapshot at any point.

---

# 🔹 Step 1: Create a Resource Group

1. Navigate to the [Azure Portal](https://portal.azure.com/).  
2. Search for **Resource groups** and click **+ Create**.  
3. Fill in:  
   - **Subscription:** select your subscription  
   - **Resource Group:** e.g., `3_Tier_RG`  
   - **Region:** e.g., `East US 2`  
4. Click **Review + Create**, then **Create**.

📷 *Refer to Screenshot:*  
<img width="772" height="224" alt="Azure_3_Tier_RG_1" src="https://github.com/user-attachments/assets/0a3fb1b8-113f-4722-a126-978adfa7cd0b" />

---

# 🔹 Step 2: Create a Virtual Network and Subnets

1. In the portal, search **Virtual networks** → **+ Create**.  
2. Fill in:  
   - **Name:** `Spoke_VNet`  
   - **Address space:** `172.16.0.0/16`  
3. Under **Subnets**, create four subnets:  
   - **Spoke_Web_Subnet:** `172.16.1.0/24`  
   - **Spoke_App_Subnet:** `172.16.2.0/24`  
   - **Spoke_DB_Subnet:** `172.16.3.0/24`  
   - **Spoke_AppGateway_Subnet:** `172.16.4.0/24` 
4. **Create**.

📷 *Refer to Screenshot:*  
<img width="758" height="260" alt="Azure_3_Tier_Vnet_3_Subnets_2" src="https://github.com/user-attachments/assets/7844bf2d-745b-4340-b88f-ded4c1920d4a" />

---

# 🔹 Step 3: Create a Virtual Machine (WebVM)

1. **Virtual machines** → **+ Create**.  
2. Fill in:  
   - **Name:** `WebVM`  
   - **Region:** same as Resource Group  
   - **Image:** Oracle Linux 9.5  
   - **Size:** choose an appropriate size  
   - **Authentication type:** Password  
   - **Inbound port rules:** allow **HTTP (80)** and **SSH (22)**  
3. **Networking:** place VM in **Spoke_Web_Subnet** of `Spoke_VNet`.  
4. **Create**.

📷 *Refer to Screenshots:*  
<img width="466" height="388" alt="Azure_3_Tier_VM_Creation_3" src="https://github.com/user-attachments/assets/65fbe50c-2aa4-461d-8301-a36dc4759a6b" />  
<img width="434" height="322" alt="Azure_3_Tier_VM_Creation_4" src="https://github.com/user-attachments/assets/a0e71394-7af5-4385-ae93-496032507134" />  
<img width="410" height="346" alt="Azure_3_Tier_VM_Creation_5" src="https://github.com/user-attachments/assets/57c1ace6-3566-4922-bc3e-cf2915f57c2b" />  
<img width="948" height="244" alt="Azure_3_Tier_VM_Creation_6" src="https://github.com/user-attachments/assets/0d649ee5-3a43-4335-9171-b4e3625caca9" />

---

## Configure WebVM

```bash
sudo dnf install -y httpd
sudo systemctl enable httpd
sudo systemctl start httpd
sudo systemctl status httpd
sudo dnf install -y python3-pip
sudo pip3 install flask psycopg2-binary
python3 --version
pip3 --version
pip3 show flask
pip3 show psycopg2-binary
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --add-port=5000/tcp --permanent
sudo firewall-cmd --reload
curl http://localhost
sudo netstat -plan | grep -i 80


```

## 📷 Refer to Screenshots

<img width="491" height="101" alt="Azure_3_Tier_VM_login_6" src="https://github.com/user-attachments/assets/8de792db-a97c-47a5-a2ec-47bbacf82503" />
<img width="949" height="473" alt="Azure_3_Tier_VM_httpd_config_7" src="https://github.com/user-attachments/assets/eb7a0633-43ec-4cff-8872-89d21fd55de0" />
<img width="948" height="443" alt="Azure_3_Tier_VM_httpd_config_8" src="https://github.com/user-attachments/assets/839dd630-643e-408c-8a11-c52f33d18d24" />
<img width="482" height="124" alt="Azure_3_Tier_VM_firwall_update_9" src="https://github.com/user-attachments/assets/3958bc53-8c35-4d34-ba56-49b78ace3569" />
<img width="717" height="322" alt="Azure_3_Tier_VM_curl_test_10" src="https://github.com/user-attachments/assets/efe329d0-a014-471a-838a-54771bb8d7e4" />
<img width="691" height="107" alt="Azure_3_Tier_netstat_11" src="https://github.com/user-attachments/assets/6e5153c1-f3d5-49ab-b817-b2846d7b9f02" />
<img width="658" height="400" alt="Azure_3_Tier_Port_12" src="https://github.com/user-attachments/assets/dbf0658f-0ed0-4c7c-87df-0c09ade6ab06" />

---

## ✅ Verify WebVM HTTP Access

**📷 Refer to Screenshots:**

<img width="484" height="122" alt="Azure_3_Tier_index_page_access_13" src="https://github.com/user-attachments/assets/9e537ab0-eb0f-4dff-917d-50207eb19666" />
<img width="359" height="137" alt="Azure_3_Tier_VM_index_html_10_1" src="https://github.com/user-attachments/assets/516a1853-47cd-4ba4-8c05-2e285f248f0c" />

---

## 🔹 Step 4: Create Custom Image using fully configured WebVM

<img width="881" height="228" alt="Azure_3_Tier_Latest_Custom_Image_98" src="https://github.com/user-attachments/assets/1badc113-1a90-4a5a-aa2a-4f3df90d4be3" />


---

## 🔹 Step 5: Create AppVM using Custom Image

- Deploy **AppVM** in **Spoke_App_Subnet** with **no public IP**.  
- SSH from **WebVM → AppVM**:

```bash
ssh azureadmin@172.16.2.5
```

## 📷 Refer to Screenshots

<img width="815" height="185" alt="Azure_3_Tier_AppVM_using_custom_image_23_1" src="https://github.com/user-attachments/assets/f17f2cf5-3ff3-4200-86db-060ca598a9ef" />  
<img width="645" height="310" alt="Azure_3_Tier_AppVM_using_custom_image_24" src="https://github.com/user-attachments/assets/aab01e5d-4852-4e41-bca8-a11d28c0d0d1" />

---

## 📝 Update AppVM

- Update `index.html` on **AppVM** to reflect AppVM’s **private IP**.  
- Verify HTTP locally:

```bash
sudo systemctl status httpd
curl http://localhost
```


## 📷 Refer to Screenshot:

<img width="837" height="464" alt="Azure_3_Tier_AppVM_index_html_25" src="https://github.com/user-attachments/assets/6381f6f5-6e18-499f-b522-e6d3ba840853" />


---

## One‑time DB Table Creation (db_connection.py)

Create `/var/www/html/db_connection.py`:

```python
# /var/www/html/db_connection.py
import psycopg2
from psycopg2 import extensions

PG_HOST = "testdb12.postgres.database.azure.com"
PG_ADMIN_DB = "postgres"        # always exists
PG_TARGET_DB = "testdb"         # the DB you want to use
PG_USER = "azureuser"
PG_PASS = "xxxxxxxxxxxxxxx"
PG_PORT = 5432

def exec_sql(dbname, sql, params=None, fetch=False, autocommit=False):
    conn = psycopg2.connect(
        host=PG_HOST, dbname=dbname, user=PG_USER, password=PG_PASS, port=PG_PORT
    )
    if autocommit:
        # Required for CREATE DATABASE
        conn.set_isolation_level(extensions.ISOLATION_LEVEL_AUTOCOMMIT)

    cur = conn.cursor()
    cur.execute(sql, params or ())
    rows = cur.fetchall() if fetch else None

    if not autocommit:
        conn.commit()

    cur.close()
    conn.close()
    return rows

# 1) Does target DB exist?
exists = exec_sql(
    PG_ADMIN_DB,
    "SELECT 1 FROM pg_database WHERE datname = %s;",
    (PG_TARGET_DB,),
    fetch=True,
)

# 2) Create DB if missing (autocommit required)
if not exists:
    exec_sql(PG_ADMIN_DB, f'CREATE DATABASE "{PG_TARGET_DB}";', autocommit=True)
    print(f"Database '{PG_TARGET_DB}' created.")
else:
    print(f"Database '{PG_TARGET_DB}' already exists.")

# 3) Ensure table exists in target DB
exec_sql(
    PG_TARGET_DB,
    """
    CREATE TABLE IF NOT EXISTS users (
        id   SERIAL PRIMARY KEY,
        name VARCHAR(100) NOT NULL,
        age  INT NOT NULL
    );
    """,
)
print("Table 'users' is ready.")

```

Run it:

```bash
cd /var/www/html
python db_connection.py
# Output: Table created successfully.
```

## Build the Web UI (index.html)

Create `/var/www/html/index.html`:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Database Entry</title>
  <style>
    body { background-color:#0074D9; color:#fff; font-family:Arial, sans-serif; }
    .container { margin:100px auto; width:300px; padding:20px; background:rgba(0,0,0,0.2); border-radius:8px; }
    input,button { width:100%; margin:8px 0; padding:8px; border-radius:4px; border:none; }
    button { background:#001f3f; color:#fff; cursor:pointer; }
    button:hover { background:#005fa3; }
  </style>
</head>
<body>
  <div class="container">
    <h2>Enter Data</h2>
    <form action="/insert" method="post">
      <input type="text" name="name" placeholder="Name" required>
      <input type="number" name="age" placeholder="Age" required>
      <button type="submit">Submit</button>
    </form>
    <form action="/view" method="get">
      <button type="submit">View Data</button>
    </form>
  </div>
</body>
</html>
```

---

## Flask App (app.py)

Create `/var/www/html/app.py`:

```python
# /var/www/html/app.py
from flask import Flask, render_template, request, redirect, url_for
import psycopg2
import psycopg2.extras

# --- DB settings (use private FQDN; DNS resolves inside your VNet) ---
PG_HOST = "testdb12.postgres.database.azure.com"  # your private FQDN
PG_DB   = "testdb"
PG_USER = "azureuser"
PG_PASS = "xxxxxxxxxxx"
PG_PORT = 5432
# ---------------------------------------------------------------------

app = Flask(__name__, template_folder="/var/www/html")

def get_conn():
    return psycopg2.connect(
        host=PG_HOST, dbname=PG_DB, user=PG_USER, password=PG_PASS, port=PG_PORT
    )

@app.route("/", methods=["GET"])
def home():
    # just render the form
    return render_template("index.html")

@app.route("/insert", methods=["POST"])
def insert():
    name = request.form.get("name")
    age  = request.form.get("age")
    message = ""
    try:
        conn = get_conn()
        cur  = conn.cursor()
        cur.execute("INSERT INTO users (name, age) VALUES (%s, %s)", (name, age))
        conn.commit()
        message = "Data submitted successfully."
    except Exception as e:
        message = f"Error: {e}"
    finally:
        try:
            cur.close(); conn.close()
        except Exception:
            pass
    # Re-render with message
    return render_template("index.html", message=message)

@app.route("/view", methods=["GET"])
def view():
    rows = []
    try:
        conn = get_conn()
        cur  = conn.cursor()
        cur.execute("SELECT id, name, age FROM users ORDER BY id DESC")
        rows = cur.fetchall()
    except Exception as e:
        return render_template("index.html", message=f"Error: {e}")
    finally:
        try:
            cur.close(); conn.close()
        except Exception:
            pass
    return render_template("index.html", rows=rows)

if __name__ == "__main__":
    # App Gateway will forward to this port (match your backend setting)
    app.run(host="0.0.0.0", port=5000)
```bash

```


🌐 NSG Update for AppSubnet

- Update AppSubnet NSG — allow inbound TCP 80 from AppGatewaySubnet (172.16.10.0/24).


## 📷 Refer to Screenshot:

<img width="938" height="227" alt="Azure_3_Tier_Allow_port80_fromAppGatewaySubnet_42" src="https://github.com/user-attachments/assets/9bf83c86-2945-4394-a796-a88bbfbe87ae" />

---

## 🔹 Step 6: Create Application Gateway

🌍 Public IP for Application Gateway

## 📷 Refer to Screenshot:

<img width="862" height="161" alt="Azure_3_Tier_Public_IP_Application_Gateway_19" src="https://github.com/user-attachments/assets/df9576c8-0269-4c06-9064-3e55eb7d6929" />
⚙️ Create Application Gateway

- Create Application Gateway in AppGatewaySubnet.

- Use the Public IP (created above) as Frontend.

- Add a Backend Pool with AppVM’s private IP.

- Create HTTP settings and Health Probe (path / or /index.html).

- Configure Listener on port 5000.

- Create a Routing Rule mapping Listener → Backend Pool.

- Click Review + Create.

## 📷 Refer to Screenshots:

<img width="473" height="402" alt="Azure_3_Tier_ApplicationGateway_Creation_26" src="https://github.com/user-attachments/assets/a94a97f3-cfea-4f55-aa33-425a29a256b9" /><br>
<img width="401" height="401" alt="Azure_3_Tier_ApplicationGateway_Creation_27" src="https://github.com/user-attachments/assets/8b7dfb8a-f3c8-4ed0-814b-e9714078e67c" /><br>
<img width="406" height="151" alt="Azure_3_Tier_ApplicationGateway_Creation_28" src="https://github.com/user-attachments/assets/b8afc4b4-10ab-4c80-8da0-2933f558af38" /><br>
<img width="286" height="407" alt="Azure_3_Tier_ApplicationGateway_Creation_29" src="https://github.com/user-attachments/assets/8086ae6d-f98b-457a-97d1-5643765551e0" /><br>
<img width="478" height="397" alt="Azure_3_Tier_ApplicationGateway_Creation_30" src="https://github.com/user-attachments/assets/86e3a657-69c6-4a72-b1d8-14563c88a15a" /><br>
<img width="920" height="245" alt="Azure_3_Tier_ApplicationGateway_Creation_31" src="https://github.com/user-attachments/assets/f7422284-c75b-4a53-9fbd-fb14b3ec8972" /><br>
<img width="428" height="368" alt="Azure_3_Tier_ApplicationGateway_Creation_32" src="https://github.com/user-attachments/assets/4510ec29-8410-423c-9b8c-1450af3f982e" /><br>
<img width="425" height="347" alt="Azure_3_Tier_ApplicationGateway_Creation_33" src="https://github.com/user-attachments/assets/ed6dc628-7ec9-4d15-929e-172ac53d0392" /><br>
<img width="418" height="413" alt="Azure_3_Tier_ApplicationGateway_Creation_34" src="https://github.com/user-attachments/assets/6e547766-ad47-423b-a76e-5c61e76b5d00" /><br>
<img width="423" height="412" alt="Azure_3_Tier_ApplicationGateway_Creation_35" src="https://github.com/user-attachments/assets/8b534ba4-7eaa-4fc6-bc55-27c84add6658" /><br>
<img width="950" height="215" alt="Azure_3_Tier_ApplicationGateway_Creation_36" src="https://github.com/user-attachments/assets/372fb9dc-e609-4969-b8c7-c37bfd5a9e7b" /><br>
<img width="465" height="399" alt="Azure_3_Tier_ApplicationGateway_Creation_37" src="https://github.com/user-attachments/assets/2e6b04e2-e9e7-4236-895b-678ff3590db0" /><br>
<img width="942" height="157" alt="Azure_3_Tier_ApplicationGateway_Creation_38" src="https://github.com/user-attachments/assets/adb319ac-71f3-44b8-948a-eddc8376c01b" />

✅ Check Backend Health

## 📷 Refer to Screenshot:

<img width="938" height="356" alt="Azure_3_Tier_ApplicationGateway_Creation_39" src="https://github.com/user-attachments/assets/a807883b-8471-4d8e-b1ba-fe0904a63ea3" />
🌐 Test Application Gateway Public IP

Copy the Public IP of the Application Gateway (e.g., http://51.8.197.173) and open it in a browser.

## 📷 Refer to Screenshots:

<img width="892" height="204" alt="Azure_3_Tier_ApplicationGateway_Creation_40" src="https://github.com/user-attachments/assets/40ddac0c-72ed-4bff-bf62-3f949e67c432" /> <img width="340" height="75" alt="Azure_3_Tier_ApplicationGateway_Creation_41" src="https://github.com/user-attachments/assets/862653b5-8886-4d00-84eb-c6128b0d79cf" /> ```

---
<img width="948" height="254" alt="Azure_3_Tier_WebVM_AppVM_using custom image_65" 
src="https://github.com/user-attachments/assets/4e8e7f40-40b8-4e83-a422-4d16b1cd61eb" /><br>
<img width="668" height="412" alt="Azure_3_Tier_AppVM_NSG_66" src="https://github.com/user-attachments/assets/0293977e-7727-48b0-bfdc-92f5a7e966d3" /><br>
<img width="955" height="331" alt="Azure_3_Tier_VNet_Subnets_68" src="https://github.com/user-attachments/assets/335cc54b-0ae3-4fcb-9794-749418d950a3" /><br>
<img width="953" height="264" alt="Azure_3_Tier_VNet_Subnets_69" src="https://github.com/user-attachments/assets/9484a830-4d41-4999-bf63-c58316797980" />
<br>
<img width="955" height="248" alt="Azure_3_Tier_AppSubnet_NSG_70" src="https://github.com/user-attachments/assets/d05f0d46-d39a-4e3e-ae55-66a6846f30da" /><br>
<img width="902" height="357" alt="Azure_3_Tier_AppGateway_Created_71" src="https://github.com/user-attachments/assets/ee438664-eb66-4161-a485-1d28d06493d9" /><br>
<img width="438" height="146" alt="Azure_3_Tier_AppGateway_Index_html_72" src="https://github.com/user-attachments/assets/944aef12-ab07-4f72-9128-e50e4405371b" /><br>
<img width="937" height="357" alt="Azure_3_Tier_AppGateway_Healthy_Backend_72" src="https://github.com/user-attachments/assets/86474019-b50e-4750-9e5e-ba34f7c652e3" /><br>
<img width="821" height="347" alt="Azure_3_Tier_AzureDB_73" src="https://github.com/user-attachments/assets/dabfcccd-9efb-4118-a7b5-c976b6d3ac88" /><br>
<img width="375" height="371" alt="Azure_3_Tier_AzureDB_74" src="https://github.com/user-attachments/assets/f42daea2-9587-4df0-816a-fe6a2d2df2d9" /><br>
<img width="371" height="398" alt="Azure_3_Tier_AzureDB_75" src="https://github.com/user-attachments/assets/c7bd2776-67cd-47dd-bd86-c6d3d20c5c81" /><br>
<img width="363" height="296" alt="Azure_3_Tier_AzureDB_76" src="https://github.com/user-attachments/assets/efd8f16b-ad33-46d4-9e5e-271dd407547a" /><br>
<img width="374" height="167" alt="Azure_3_Tier_AzureDB_77" src="https://github.com/user-attachments/assets/088de40c-e592-4106-9f99-8a529f468b08" /><br>
<img width="363" height="160" alt="Azure_3_Tier_AzureDB_78" src="https://github.com/user-attachments/assets/ffa64199-ad65-41c9-8219-392dac92d6f9" /><br>
<img width="528" height="409" alt="Azure_3_Tier_AzureDB_79" src="https://github.com/user-attachments/assets/c9102e14-2700-4ad6-b5c7-a65af5a02bbd" /><br>
<img width="956" height="238" alt="Azure_3_Tier_DBSubnet_NSG_80" src="https://github.com/user-attachments/assets/46fbd953-7a0c-445a-8a7d-91acf5ce3c08" /><br>
<img width="941" height="233" alt="Azure_3_Tier_DBSubnet_NSG_81" src="https://github.com/user-attachments/assets/1e70b322-4bcf-40ec-b18c-3c975aa10b39" /><br>
<img width="956" height="356" alt="Azure_3_Tier_AppGateway_Healthy_Backend_5000_84" src="https://github.com/user-attachments/assets/cca36b5d-1d47-4359-974d-8ab72d570b5c" /><br>
<img width="839" height="497" alt="Azure_3_Tier_app_py_86" src="https://github.com/user-attachments/assets/2b1f31fe-d4ea-4bb4-805d-7e983c5ea080" /><br>
<img width="778" height="373" alt="Azure_3_Tier_AppGateway_IP_Browser_Connect_85" src="https://github.com/user-attachments/assets/be940e6d-7de2-41dc-bab2-a82927f58b41" /><br>
<img width="662" height="361" alt="Azure_3_Tier_DB_Connect_87" src="https://github.com/user-attachments/assets/b4e2f8e8-5ec0-44ee-9c01-4cd71a40e44b" /><br>
<img width="761" height="416" alt="Azure_3_Tier_DB_Connect_88" src="https://github.com/user-attachments/assets/ed8d47d5-1a3d-42bf-98cb-797fc46afd54" />


