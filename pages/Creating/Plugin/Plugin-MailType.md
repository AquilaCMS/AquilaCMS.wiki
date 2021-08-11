# <h1 id="top" style="font-size:50px">Plugin Creation</h1>

---

# I. Bonus : Create a mailType

In Aquila's back office, you can create mails and assign them a mailType. This is what we will create here.
To add this mailType, you need to edit two files.

Firstly, go to `info.json` and add a line in `info` object :

```json
{
    "info" :{
        //other attributes here
        "mailTypeCode": ["baseMail1", "baseMail2"]
    }
}
```

> Legend :
>
> - `baseMail1` is the code of the mailType you want to create
> - `baseMail2` is the code of the second mailType you want to create (if needed)
> - You can add another mailType by adding another code like we did for `baseMail2`

This new property `mailTypeCode` will be used at the unint of the plugin, all `mailTypeCode` will be deleted from the database.

After doing that, we need to edit the `initAfter.js` file.
At the top of this file, we need to add these two lines :

```javascript
const {info, custom}   = require('./info');
const ServicesMailType = require('../../services/mailType');
```

In the `module.exports` function, add the following code :

```javascript
try {
    // Creation of the new mail type
    const MailTypes   = await ServicesMailType.getMailTypes();
    let countMailType = MailTypes.length;
    // Check if it already exists
    const resultOne = await ServicesMailType.getMailType(info.mailTypeCode[0]);
    if (!resultOne) {
        // If it doesn't exist, we create it
        await ServicesMailType.setMailType({
            code     : info.mailTypeCode[0],
            name     : 'Base plugin - New Type of Mail',
            position : countMailType
        });
        countMailType++;
    }
    // Do it again for other mail types
    const resultTwo = await ServicesMailType.getMailType(info.mailTypeCode[1]);
    if (!resultTwo) {
        // If it doesn't exist, we create it
        await ServicesMailType.setMailType({
            code     : info.mailTypeCode[1],
            name     : 'Base plugin - Second New Type of Mail',
            position : countMailType
        });
        countMailType++;
     }
    // etc ..
} catch (error) {
    console.error('Base-plugin - : ', error);
}
```

> Legend :
>
> - in `info.mailTypeCode[x]`, x is the index of your mailType in the array added in `info.json`
> - `'Base plugin - New Type of Mail'` and `'Base plugin - Second New Type of Mail'` are the names which will be visible in mail creation
> - `position: countMailType` is the position of your new type on the list of types already existing. It is the reason why we need to increment `countMailType` if we want to add another mailType
