# XCA PKI Setup & Digital Signature Guide (Debian 12)

## 1. Installation of XCA and Required Tools
Open a terminal and install XCA along with NSS tools (for certificate management) and Poppler utilities (for PDF signature verification):

```bash
sudo apt update
sudo apt install -y xca libnss3-tools poppler-utils
```

Launch XCA from your application menu or by running `xca &` in the terminal.

## 2. Folder Setup for Certificates
Create the main directory and three subfolders:

```bash
mkdir -p ~/xca-pki/{001-RootCA,002-SubCA,003-Tinku}
```

## 3. Creating the Root CA Database
- In **XCA**, go to **File > New DataBase**.
- Save the `.xdb` file inside `~/xca-pki/001-RootCA` and set a strong database password.

## 4. Creating a Reusable Certificate Template
- Go to the **Templates** tab and click **New Template**.
  - Select **Create an empty template**.
  - Name the template: **Shuhari General Template**.
  - Set **Organizational Unit Name** to **IS** (leave **Common Name** and **Email** empty).
  - Fill in the remaining organization details and click **OK**.
- Export the template to `~/xca-pki/`.

## 5. Generating the Root CA Private Key
- Go to the **Private Keys** tab and click **New Key**.
- Name the key **Shuhari Root CA**, choose your key type/size (e.g., RSA 4096-bit), and click **Create**.

## 6. Creating and Self-Signing the Root CA Certificate
- Go to the **Certificates** tab and click **New Certificate**.
- In the **Source** tab:
  - Select **Create a self signed certificate with the serial**.
  - Select **Shuhari General Template** and click **Apply subject**.
  - Select **[default] CA** and click **Apply extensions**.
- In the **Subject** tab:
  - Set **Internal name** to **Shuhari Root CA Certificate**.
  - Set **Common Name** to **ShuHaRi Root CA**.
  - Set **Email** to `info@shuhari.local`.
  - Select **Shuhari Root CA** as the Private Key.
- In the **Extensions** tab, verify the validity period (e.g., **10 years**).
- In the **Key usage** tab, confirm **Certificate Sign** and **CRL Sign** are selected.
- Click **OK** to create the certificate.

## 7. Exporting the Root CA Certificate
- Select **Shuhari Root CA Certificate** and click **Export**.
- Choose **PEM (*.crt)** format and save it in `~/xca-pki/001-RootCA/ShuHaRi_Root_CA.crt`.
- Close the Root CA database (**File > Close DataBase**).

## 8. Creating the SubCA Database & Private Key
- Create a new database inside `~/xca-pki/002-SubCA` and set a password.
- Go to the **Templates** tab and import **Shuhari General Template** from `~/xca-pki/`.
- Go to the **Private Keys** tab, click **New Key**, and name it **ShuHaRi subca private key**.

## 9. Creating and Exporting the SubCA CSR
- Go to the **Certificate signing requests** tab and click **New Request**.
- In the **Source** tab:
  - Select **Shuhari General Template** and click **Apply subject**.
  - Select **[default] CA** and click **Apply extensions**.
- In the **Subject** tab:
  - Set **Internal name** to **shuhari sub ca**.
  - Set **Common Name** to **ShuHaRi Sub CA**.
  - Set **Email** to `info@shuhari.local`.
  - Select **ShuHaRi subca private key** as the Private Key.
- Click **OK**, then export the CSR to `~/xca-pki/002-SubCA/ShuHaRi_Sub_CA.csr`.
- Close the SubCA database.

## 10. Signing the SubCA CSR with the Root CA
- Open the **Root CA database** (`~/xca-pki/001-RootCA`).
- Import `ShuHaRi_Sub_CA.csr` in the **Certificate signing requests** tab.
- Go to **Certificates > New Certificate**.
- In the **Source** tab:
  - Select **Sign this certificate signing request** > **shuhari sub ca**.
  - Check **Copy extensions from the request**.
  - Select **Use this Certificate for signing** > **Shuhari Root CA Certificate**.
  - Select **[default] CA** and click **Apply extensions**.
- In the **Extensions** tab, set the validity period to **5 years**.
- Click **OK** to sign the SubCA certificate.
- Export the signed SubCA certificate as **PEM chain (*.pem)** to `~/xca-pki/002-SubCA/ShuHaRi_Sub_CA_Certificate.pem` (also export a single **PEM (*.crt)** copy as `ShuHaRi_Sub_CA.crt` for Debian's system trust store).
- Close the Root CA database.

## 11. Importing the Signed Certificate into the SubCA Database
- Open the **SubCA database** (`~/xca-pki/002-SubCA`).
- Go to the **Certificates** tab and import `ShuHaRi_Sub_CA_Certificate.pem`.
- Confirm the **Root CA > SubCA** hierarchy is visible, then close the SubCA database.

## 12. Creating Tinku’s Database, Private Key, and CSR
- Create a new database inside `~/xca-pki/003-Tinku` and set a password.
- Import **Shuhari General Template** from `~/xca-pki/`.
- In **Private Keys**, create **tinku private key**.
- In **Certificate signing requests**, click **New Request**:
  - In **Source**, apply **Shuhari General Template** (**Apply subject**).
  - In **Subject**, set **Internal name** to **tinku CSR**, fill in Tinku’s **Common Name** and **Email**, and select **tinku private key**.
  - In **Key usage**, select **Digital Signature** and **Content Commitment (Non-Repudiation)**.
  - Click **OK** and export the CSR to `~/xca-pki/003-Tinku/tinku.csr`.
- Close Tinku’s database.

## 13. Issuing Tinku’s Certificate from the SubCA
- Open the **SubCA database** (`~/xca-pki/002-SubCA`).
- Import `tinku.csr` in the **Certificate signing requests** tab.
- Go to **Certificates > New Certificate**:
  - Select **Sign this certificate signing request** > **tinku CSR**.
  - Select **Use this Certificate for signing** > **ShuHaRi Sub CA**.
  - In **Extensions**, set **Type** to **End Entity** and validity to **1 year**.
  - In **Key usage**, select **Digital Signature** and **Content Commitment (Non-Repudiation)**.
  - Click **OK**.
- Export Tinku’s certificate as **PEM chain (*.pem)** to `~/xca-pki/003-Tinku/Tinku_Certificate.pem`.
- Close the SubCA database.

## 14. Exporting Tinku’s `.p12` / `.pfx` Bundle
- Open **Tinku’s database** (`~/xca-pki/003-Tinku`).
- Go to **Certificates** and import `Tinku_Certificate.pem` (it will automatically link to **tinku private key**).
- Select Tinku’s certificate, click **Export**, and choose **PKCS #12 with certificate chain (*.p12)**.
- Save it as `~/xca-pki/003-Tinku/Tinku_Certificate.p12` and set an export password.

## 15. Trusting the Root CA and SubCA System-Wide in Debian 12
Copy the `.crt` files into Debian's local CA trust directory and update the system trust store:

```bash
sudo cp ~/xca-pki/001-RootCA/ShuHaRi_Root_CA.crt /usr/local/share/ca-certificates/
sudo cp ~/xca-pki/002-SubCA/ShuHaRi_Sub_CA.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

Verify the output shows `2 added`.

## 16. Importing Tinku’s Certificate for LibreOffice and Browsers (NSS)
LibreOffice on Debian 12 uses the NSS certificate database (shared with Firefox/Thunderbird).

### Option A: Via Firefox (GUI)
1. Open **Firefox** and go to **Settings > Privacy & Security > Certificates > View Certificates**.
2. Under the **Authorities** tab, click **Import**, select `~/xca-pki/001-RootCA/ShuHaRi_Root_CA.crt`, and check both trust boxes.
3. Under the **Your Certificates** tab, click **Import**, select `~/xca-pki/003-Tinku/Tinku_Certificate.p12`, and enter the export password.

### Option B: Via Command Line (`pk12util` & `certutil`)
```bash
mkdir -p ~/.pki/nssdb
certutil -d sql:$HOME/.pki/nssdb -A -t "CT,C,C" -n "ShuHaRi Root CA" -i ~/xca-pki/001-RootCA/ShuHaRi_Root_CA.crt
pk12util -d sql:$HOME/.pki/nssdb -i ~/xca-pki/003-Tinku/Tinku_Certificate.p12
```

*(Note: In LibreOffice, you can point to your preferred NSS directory under **Tools > Options > LibreOffice > Security > Certificate Path**.)*

## 17. Verifying Digital Signature in LibreOffice Writer (Document & PDF)
- **Sign a Document (`.odt` / `.docx`):**
  1. Open **LibreOffice Writer**, add some text, and **save** the document.
  2. Go to **File > Digital Signatures > Digital Signatures**.
  3. Click **Sign Document**, select Tinku’s certificate, and click **Sign**.
  4. Verify the status bar displays a valid signature icon.

- **Sign and Verify a PDF:**
  1. In **LibreOffice Writer**, go to **File > Export As > Export as PDF**.
  2. Open the **Digital Signatures** tab, click **Select**, choose Tinku’s certificate, and click **Export** (save as `signed.pdf`).
  3. Verify the PDF signature from the terminal using `pdfsig`:

```bash
pdfsig signed.pdf
```

Confirm the output reports **Signature Validation: Signature is Valid.**