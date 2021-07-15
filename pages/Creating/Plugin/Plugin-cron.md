<h1 id="top" style="font-size:50px">Plugin Cron</h1>

# How to add a cron to Aquila

You may want to add a cron to Aquila ! And we can do it !

## I. modify `info.json`

You need to add the `cronNames` attributes

```json
{
    "info": {
        "name": "NAME",
        "cronNames": ["name"],
        ...
    }
}
```

## II. Change the `initAfter.js`

```js
const {info} = require('./info');
const ServiceJob = require('../../services/job');
module.exports = async function (resolve, reject, server, app, passport) {
    try{
        // other things
        const cronName = info.cronNames[0]
        const jobExists = await ServiceJob.getModuleJobByName(cronName);
        if (!jobExists) {
            try {
                await ServiceJob.setJob(undefined, cronName, '0 7 * * *',
                '/link/to/correct/file/and/function', 
                {
                    fr: 'French little desc',
                    en:'English little desc'
                }, '', 'user', '', true, '');
            } catch (error) {
                console.error(error);
            }
        } else {
            const mongoose = require('mongoose');
            await mongoose.connection.db.collection('agendaJobs').findOneAndUpdate({ name: cronName }, {
                $set: {
                    'data.comment': {
                        fr: 'French little desc',
                        en: 'English little desc'
                    }
                }
            });
        }
        // other things
        resolve();
    } catch (err) {
        console.error("NAME_OF_YOUR_MODULE -> initAfter.js :", err)
        reject(err);
    }
};
```

> Legend :
>
> - rember to use `try` `catch`
> - `setJob` parameters are `(_id, name, repeatInterval, api, comment = '', method = 'service', flag = 'user', lastExecutionResult = '', fromServer = false, params = '')`
> - link to a function looks like that : `/modules/NAME_OF_YOUR_MODULE/services/YOUR_SERVICE_NAME/YOUR_FUNCTION`

## III. Common error

If your function defined at `/modules/NAME_OF_YOUR_MODULE/services/YOUR_SERVICE_NAME/YOUR_FUNCTION` have parameters, you have to manage them
