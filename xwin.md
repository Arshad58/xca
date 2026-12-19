# XCA PKI Setup & Digital Signature Guide (Windows)

## 1. Installation of XCA
- Install **XCA** on your Windows machine using the **Typical** installation option.
- Complete the installation and launch **XCA**.

## 2. Folder Setup for Certificates
- Create a main folder (in a location of your choice) and add three subfolders inside it:
  - `001-RootCA`
  - `002-SubCA`
  - `003-Tinku`

## 3. Creating the Root CA Database
- Open **XCA** and go to **File > New DataBase**.
- Save the `.xdb` file inside the `001-RootCA` folder and set a strong database password.

## 4. Creating a Reusable Certificate Template
- Navigate to the **Templates** tab and click **New Template**.
  - Select **Create an empty template**.
  - Name the template: **Shuhari General Template**.
  - Set **Organizational Unit Name** to **IS** (leave **Common Name** and **Email** empty).
  - Fill in the remaining organization details (Country, State, Locality, Organization) and click **OK**.
- Select the template, click **Export**, and save it to the main folder containing `001-RootCA`, `002-SubCA`, and `003-Tinku`.

## 5. Generating the Root CA Private Key
- Go to the **Private Keys** tab and click **New Key**.
- Name the key **Shuhari Root CA**, choose your key type/size (e.g., RSA 4096-bit), and click **Create**.

## 6. Creating the Root CA Certificate
- Switch to the **Certificates** tab and click **New Certificate**.
- Go to the **Source** tab:
  - Select **Create a self signed certificate with the serial**.
  - Under **Template for the new certificate**, select **Shuhari General Template** and click **Apply subject**.
- Go to the **Subject** tab:
  - Set **Internal name** to **Shuhari Root CA Certificate**.
  - Set **Common Name** to **ShuHaRi Root CA**.
  - Set **Email** to `info@shuhari.local`.
  - Select **Shuhari Root CA** as the Private Key.

## 7. Applying Extensions and Self-Signing the Root CA
- Return to the **Source** tab, select the **[default] CA** template, and click **Apply extensions**.
- Go to the **Extensions** tab and verify the validity period (e.g., **10 years**).
- Go to the **Key usage** tab and confirm **Certificate Sign** and **CRL Sign** are selected.
- Click **OK** to generate the self-signed Root CA certificate.

## 8. Exporting the Root CA Certificate
- Select **Shuhari Root CA Certificate** in the **Certificates** tab and click **Export**.
- Choose **PEM (*.crt)** format and save it inside `001-RootCA` as `ShuHaRi_Root_CA.crt`.
- Close the Root CA database (**File > Close DataBase**).

## 9. Creating the SubCA Database
- Create a new database (**File > New DataBase**) inside `002-SubCA` and set a database password.
- Go to the **Templates** tab, click **Import**, and import **Shuhari General Template** from the main folder.

## 10. Generating the SubCA Private Key
- Go to the **Private Keys** tab and click **New Key**.
- Name the key **ShuHaRi subca private key** and click **Create**.

## 11. Creating and Exporting the SubCA CSR
- Go to the **Certificate signing requests** tab and click **New Request**.
- In the **Source** tab:
  - Select **Shuhari General Template** and click **Apply subject**.
  - Select **[default] CA** and click **Apply extensions**.
- In the **Subject** tab:
  - Set **Internal name** to **shuhari sub ca**.
  - Set **Common Name** to **ShuHaRi Sub CA**.
  - Set **Email** to `info@shuhari.local`.
  - Select **ShuHaRi subca private key** as the Private Key.
- Review all tabs and click **OK** to create the CSR.
- Select the CSR, click **Export**, and save it inside `002-SubCA` as `ShuHaRi_Sub_CA.csr`.
- Close the SubCA database.

## 12. Signing the SubCA CSR with the Root CA
- Open the **Root CA database** (`001-RootCA`).
- Go to the **Certificate signing requests** tab, click **Import**, and import `ShuHaRi_Sub_CA.csr` from `002-SubCA`.
- Go to the **Certificates** tab and click **New Certificate**.
- In the **Source** tab:
  - Select **Sign this certificate signing request** and choose **shuhari sub ca**.
  - Check **Copy extensions from the request** and **Modify the subject of the request** (if needed).
  - Select **Use this Certificate for signing** and choose **Shuhari Root CA Certificate**.
  - Select **[default] CA** and click **Apply extensions**.
- In the **Extensions** tab, set the validity period to **5 years** (shorter than the Root CA).
- Click **OK** to sign the SubCA certificate. You will now see **SubCA** nested under **Root CA**.

## 13. Exporting the Signed SubCA Certificate Chain
- Select the signed **ShuHaRi Sub CA** certificate and click **Export**.
- Choose **PEM chain (*.pem)** format and save it inside `002-SubCA` as `ShuHaRi_Sub_CA_Certificate.pem`.
- Close the Root CA database.

## 14. Importing the Signed Certificate into the SubCA Database
- Open the **SubCA database** (`002-SubCA`).
- Go to the **Certificates** tab, click **Import**, and import `ShuHaRi_Sub_CA_Certificate.pem`.
- Verify that the hierarchy displays **Root CA** above **SubCA** and that the SubCA certificate is paired with its private key.
- Close the SubCA database.

## 15. Creating Tinku’s Database and Private Key
- Create a new database (**File > New DataBase**) inside `003-Tinku` and set a database password.
- Go to the **Templates** tab and import **Shuhari General Template** from the main folder.
- Go to the **Private Keys** tab, click **New Key**, and name it **tinku private key**.

## 16. Creating and Exporting Tinku’s CSR
- Go to the **Certificate signing requests** tab and click **New Request**.
- In the **Source** tab, select **Shuhari General Template** and click **Apply subject**.
- In the **Subject** tab:
  - Set **Internal name** to **tinku CSR**.
  - Fill in Tinku’s **Common Name** and **Email**.
  - Select **tinku private key** as the Private Key.
- In the **Key usage** tab, select **Digital Signature** and **Content Commitment (Non-Repudiation)**.
- Click **OK** to create the CSR.
- Export the CSR into `003-Tinku` as `tinku.csr`.
- Close Tinku’s database.

## 17. Issuing Tinku’s Certificate from the SubCA
- Open the **SubCA database** (`002-SubCA`).
- Go to the **Certificate signing requests** tab and import `tinku.csr` from `003-Tinku`.
- Go to the **Certificates** tab and click **New Certificate**.
- In the **Source** tab:
  - Select **Sign this certificate signing request** and choose **tinku CSR**.
  - Select **Use this Certificate for signing** and choose **ShuHaRi Sub CA**.
- In the **Extensions** tab:
  - Set **Type** (Basic Constraints) to **End Entity**.
  - Set the validity period to **1 year**.
- In the **Key usage** tab, select **Digital Signature** and **Content Commitment (Non-Repudiation)**.
- Click **OK** to issue Tinku’s certificate.
- Export Tinku’s certificate in **PEM chain (*.pem)** format into `003-Tinku` as `Tinku_Certificate.pem`.
- Close the SubCA database.

## 18. Exporting Tinku’s `.pfx` Bundle from Tinku’s Database
- Open **Tinku’s database** (`003-Tinku`).
- Go to the **Certificates** tab, click **Import**, and import `Tinku_Certificate.pem` from `003-Tinku` (XCA will automatically pair it with **tinku private key**).
- Select Tinku’s certificate, click **Export**, and choose **PKCS #12 with certificate chain (*.p12 / *.pfx)**.
- Save it in `003-Tinku` as `Tinku_Certificate.pfx` and set an export password.

## 19. Trusting the Root CA and SubCA in Windows
- Press `Win + R`, type `certmgr.msc`, and press **Enter** to open **Certificate Manager**.
- **Import Root CA:**
  - Go to **Trusted Root Certification Authorities > Certificates**.
  - Right-click > **All Tasks > Import** and select `ShuHaRi_Root_CA.crt` from `001-RootCA`.
  - Accept the security prompt and verify it appears in the list.
- **Import SubCA:**
  - Go to **Intermediate Certification Authorities > Certificates**.
  - Right-click > **All Tasks > Import** and select `ShuHaRi_Sub_CA_Certificate.pem` from `002-SubCA`.

## 20. Importing Tinku’s Certificate in Windows
- In **Certificate Manager** (`certmgr.msc`), go to **Personal > Certificates**.
- Right-click > **All Tasks > Import** and select `Tinku_Certificate.pfx` from `003-Tinku`.
- Enter the `.pfx` export password and complete the wizard.
- Verify Tinku’s certificate appears under **Personal > Certificates**.

## 21. Verifying Digital Signature in Microsoft Word
- Create a new Word document, add some text, and **save** the file.
- **For a visible signature line:** Go to **Insert > Signature Line > Microsoft Office Signature Line**, fill in the details, click **OK**, then double-click the signature box and sign with Tinku’s certificate.
- **For an invisible signature:** Go to **File > Info > Protect Document > Add a Digital Signature** and sign with Tinku’s certificate.
- Confirm the document displays as digitally signed and valid.

## 22. Verifying Digital Signature in PDF (Adobe Acrobat Reader)
- Open **Adobe Acrobat Reader** and enable Windows trust integration:
  - Go to **Menu / Edit > Preferences > Signatures > Verification > More > Windows Integration**.
  - Check **Validating Signatures** and click **OK**.
- Create a non-signed Word document and export/print it as a **PDF**.
- Open the PDF in **Adobe Acrobat Reader**.
- Select **Use a Certificate > Digitally Sign**.
- Drag a box on the page where you want the signature, select Tinku’s certificate, click **Continue**, and click **Sign**.
- Save the signed PDF, reopen it, and verify that Tinku’s digital signature is shown as **Valid**.