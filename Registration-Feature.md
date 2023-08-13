# Powerapps-Login-And-Registration-Screen

![](https://miro.medium.com/v2/resize:fit:2000/format:webp/1*ri_IQr_oyxf2s7wx8enzGg.png)

# Data Connections
1. Create a SharePoint List named **LoginDemo** that stores users' records. Below are the columns to be created. All columns should be a **single line of text**.
   * `Title` (I used SharePoint's title column for the User FullName)
   * `UserName`
   * `Password`
   * `EmailAddress`

2. Add the **Gmail connector** to power apps.

# Steps
![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*vo-coBCLfaUscPcnzycK5g.png)

**Step 1** 

Add two blank screens to the canvas and name the first screen the **Home Screen**. Paste the below codes in the **onVisible** and **Fill properties** of the **Home Screen**.

   * **OnVisible:** ` Set(gblShowErrorImage, false );
      ClearCollect(
         colMenuTable,
         {
             Name: "Log in",
             Value: 1
         },
         {
             Name: "Register",
             Value: 2
         },
         {
             Name: "Forgot Password",
             Value: 3
         }
      );`

   * **Fill:** `ColorFade( RGBA(22, 255, 89, 1), 90%)`

**Step 2** 

Add a **horizontal container** to the home screen and set its properties to the values below. This container should cover the entire width and height of the screen.

   * **Justify:** `Center`
   * **Align:** `Center`
   * **Width:** `Parent.Width`
   * **Height:** `Parent.Height`
   * **Gap:** `15`
   * **Fill:** `Transparent`

**Step 3** 

Add **two non-responsive containers** into the vertical container created in Step 1 and set their properties to the values provided below.
   * **Height:** `720`
   * **Align in container:** `Set by container` and `Center`
   * **Flexible width:** `Off`
   * **Width:** `650`
   * **All paddings:** `0`
   * **Border radius:** `8`
   * **Drop shadow:** `Bold`

**Step 4** 

Add an **HTML Control** to the left-sided container and insert the code below into its **text property**. Set its **Height** and **Width** to desired values and add a desired image or background colour for the container background as shown in the image above.

   **HTML Text Property:** `<div style= 'padding:15px;height:100px; width: "&Parent.Width &"px;  
   text-align:center; font-size:4.5em; font-family: Trebuchet MS; 
   font-weight:900'>Application Registration Demo</div>`

**Step 5** 

Add a **blank vertical gallery** into the left-sided container as seen above and name it **MenuGallery**. Also, add a **button control** to the gallery template and adjust their **X** and **Y** properties to achieve a similar appearance to what is displayed above, then use the values provided below to set the other properties.

   * **Gallery Items:** `colMenuTable`

   * **Gallery On Select:** `Switch(ThisItem.Name, "Log in", UpdateContext({locPasswordError: false}); Set(gblBlankEntry,false),  
 "Register", UpdateContext({locUsernameError: false}); UpdateContext({locPasswordError: false});)`

   * **Button Text:** `ThisItems.Name`

   * **Button Fill:** `ColorFade(
      Switch(ThisItem.Name, "Log in", RGBA(24,156,21,1), "Register", RGBA(26, 26, 26, 0.6), "Forgot Password", Color.OrangeRed),-10%)`
