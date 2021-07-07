# <h1 id="top" style="font-size:50px">Plugin Creation</h1>

---

# I. Bonus : Create a mailType

In admin part of Aquila, you can create mails. When you want to add a new mail, you can choose a mailType. This is what we will create here.
To add this mailType, we need to edit two files.

Firstly, go to `info.json` and add a line in `info` object :

```json
{
    "info" :{
        //others attribute here
        "mailTypeCode": ["baseMail1", "baseMail2"]
    }
}
```

> Legend :
>
> - `baseMail1` is the code of the mailType you want to create
> - `baseMail2` is the code of the second mailType you want to create (if needed)
> - You can add another mailType by adding another code like we did for `baseMail2`

After doing that, we need to edit the `initAfter.js` file.
At top of this file, we need to add these two lines :

```javascript
const {info, custom}    = require('./info');
const {MailType}        = require('../../orm/models');
```

In the `module.exports` function, you will add this code :

```javascript
try {
    // get all existing mailTypeCode, and watch if the new one is already existing
    let countMailType = await MailType.estimatedDocumentCount();
    // Creation of the new mail type
    const resultOne   = await MailType.findOne({code: info.mailTypeCode[0]});
    if (!resultOne) {
        await MailType.create({code: info.mailTypeCode[0], name: 'Base plugin - New Type of Mail', position: countMailType});
        countMailType++;
    }
    // Creation of the second mail
    const resultTwo = await MailType.findOne({code: info.mailTypeCode[1]});
    if (!resultTwo) {
        await MailType.create({code: info.mailTypeCode[1], name: 'Base plugin - Second New Type of Mail', position: countMailType});
    }
} catch (error) {
    console.error('Base-plugin - : ', error);
}
```

> Legend :
>
> - in `info.mailTypeCode[x]`, x is the index of your mailType in the array added in `info.json`
> - `'Base plugin - New Type of Mail'` and `'Base plugin - Second New Type of Mail'` are the names which will be visible in mail creation
> - `position: countMailType` is the position of your new type on the list of types already existing. It is the reason why we need to increment `countMailType` if we want to add another mailType
