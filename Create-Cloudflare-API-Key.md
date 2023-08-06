First Login into your Cloudflare Account.

On the Top right Corner you should see the User Icon, click on that.

Then a drop down menu should appear, click on "My Profile".

![grafik](https://github.com/ARC-XX/cloudflare_api_dns_backup/assets/76841018/604a0b07-c172-43b3-b765-828f002abe16)

On the left click on the "API Token" menu option.

Now in the middle of the Side you should see "API Tokens" and a create Token button click on the "create" Button.

![grafik](https://github.com/ARC-XX/cloudflare_api_dns_backup/assets/76841018/48acbf14-2109-4d1a-9e1e-040b6dfd8644)

Now you can choose from a "API Token template" or create a "custom Template".

For ease of use we choose the "Edit zone DNS" template.

![grafik](https://github.com/ARC-XX/cloudflare_api_dns_backup/assets/76841018/beb099fa-8107-4d54-923e-01e12ac3453d)

Now just change the "Permissions" from "Edit" to "Read".

In the "Zone Ressources" you can pin the API Token to only have the above permissions in a specific DNS Zone.

At "Client IP Address Filtering" you can add your public IP but only if you have an static IP Address from your ISP.

Under "TTL" you can choose a Lifetime for the API Token, if u want to. 

![grafik](https://github.com/ARC-XX/cloudflare_api_dns_backup/assets/76841018/1171610c-4f9f-41bf-87c0-03b97c095180)

After you click on "continue on summary" you get to see you API Token.

You can only see the Token here and never again after you close the Windows, so safe the Token.

![grafik](https://github.com/ARC-XX/cloudflare_api_dns_backup/assets/76841018/a1cc1c0d-92b3-4fcf-8371-76917f600d61)

Now you created your API Token and can add it to your Bash script.