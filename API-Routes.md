# Public Routes
Public Routes are... fill in this part

# Restricted Routes
Restricted routes are routes that need... fill in this part

## [Certification](https://github.com/Trove-Ethics-Alliance/API/blob/master/Routes/Restricted/Certification.js)

### [POST Method](https://github.com/Trove-Ethics-Alliance/API/blob/3b9b456a7e12ed5bc0564108ec29e91bf4c921e3/Routes/Restricted/Certification.js#L13)
| To Register a new Certificate as a document in the MongoDB Database. |
| :--: |
<details>

**Full Section Code**
```javascript
// Create a new certificate document.
router.post('/certificate/guild', authJWT, async (req, res) => {
    try {
        // Destructuring assignment.
        const { name, discord, description, joinworld, requirements, representatives } = req.body;

        // Check if required name parameter is provided.
        if (!name) return res.status(400).json({ message: 'Required name parameter is missing' });

        // Find a document for this clubID int the certificate database using id field.
        const guildExist = await mongoCertificate.findOne({ name });

        // Response when the guild document is found.
        if (guildExist) return res.status(400).json({ message: `'${guildExist.name}' club is already certified.` });

        const newCertificate = mongoCertificate({
            name,
            discord,
            description,
            joinworld,
            requirements,
            representatives
        });

        // Save the new document and send API response.
        await newCertificate.save()
            .then(doc => {

                // Response when document is saved successfully.
                res.status(200).json({ message: `A new club '${doc.name}' successfully certified.`, doc });
            });
    } catch (error) {
        new APIError(fileName, error, res);
    }
});
```
***
**Explanation and Breakdown of Section Code**
```javascript
        // Destructuring assignment.
        const { name, discord, description, joinworld, requirements, representatives } = req.body;
```
Destructuring the request body data coming from the API request and putting them into individual variables

`name`, `discord`, `description`, `joinworld`, `requirements`, `representatives`

***
```javascript
        // Check if required name parameter is provided.
        if (!name) return res.status(400).json({ message: 'Required name parameter is missing' });
```
Due to names being one of the required parameter provided in the data posted to this `PATH`, this snippet of code above checks if the name variable is given. and if the name parameter is undefined `if (!name)` then it will return an error that the name parameter is missing `return res.status(400).json({ message: 'Required name parameter is missing' })`.
***
```javascript
        // Find a document for this clubID int the certificate database using id field.
        const guildExist = await mongoCertificate.findOne({ name });
```
Then if the name variable is provided, it will pass the name info the function `findOne` in `mongoCertificate.findOne` to search the MongoDB databse for the Club's Certificate.
***
```javascript
        // Response when the guild document is found.
        if (guildExist) return res.status(400).json({ message: `'${guildExist.name}' club is already certified.` });
```
This checks `if (guildExist)` it will return an error that this club is already certified ```return res.status(400).json({ message: `'${guildExist.name}' club is already certified.` });```. If the club is not found, it means that the club isn't Certified yet.
***
```javascript
        const newCertificate = mongoCertificate({
            name,
            discord,
            description,
            joinworld,
            requirements,
            representatives
        });
```
This snippet of code adds the guild certificate information into the database if it passes all the previous checks.
***
```javascript
// Save the new document and send API response.
        await newCertificate.save()
            .then(doc => {

                // Response when document is saved successfully.
                res.status(200).json({ message: `A new club '${doc.name}' successfully certified.`, doc });
            });
```
This last snippet awaits for the newCertificate to save `await newCertificate.save()` then give a response that the new club has been successfully certified ```res.status(200).json({ message: `A new club '${doc.name}' successfully certified.`, doc });```.

</details>

### [GET Method](https://github.com/Trove-Ethics-Alliance/API/blob/3b9b456a7e12ed5bc0564108ec29e91bf4c921e3/Routes/Restricted/Certification.js#L43)
| To find a Certificate Document in the MongoDB Database |
| :--: |
<details>

**Full Section Code**
```javascript
// Find certificate document.
router.get('/certificate/guild', authJWT, async (req, res) => {

    try {
        const documentID = req.query.id;
        const clubName = req.query.name;
        const clubDiscordID = req.query.discord;

        // Check if at least query parameter is present.
        if (!documentID && !clubDiscordID && !clubName) return res.status(400).json({ message: 'Missing query parameters' });

        // Check if the ID query parameter is a valid MongoDB _ID object.
        if (documentID && !mongoose.Types.ObjectId.isValid(documentID)) return res.status(400).json({ message: 'Document ID is not valid.' });

        // This search with OR statement will try to find one document that matches the criteria.
        const mongoOptions = {
            $or: [
            ]
        };

        // Fill mongoOptions OR array with available options.
        if (documentID) mongoOptions.$or.push({ _id: documentID });
        if (clubName) mongoOptions.$or.push({ name: { $regex: clubName, $options: 'i' } });
        if (clubDiscordID) mongoOptions.$or.push({ discord: clubDiscordID });

        // Check if guild Exists from provided options.
        const guildExist = await mongoCertificate.findOne(mongoOptions).select('name discord description joinworld requirements representatives');

         // Empty reponse with status 200 when 'guildExist' is not found.
        if (!guildExist) return res.status(200).json();

        // Reponse with status 200 with the document object for the guild.
        res.status(200).json(guildExist);

    } catch (error) {
        new APIError(fileName, error, res);
    }
});
```
***
**Explanation and Breakdown of Section Code**
```javascript
        const documentID = req.query.id;
        const clubName = req.query.name;
        const clubDiscordID = req.query.discord;
```
Assigning variables `documentID`, `clubName`, `clubDiscordID` from request query `req.query` `id` `name` `discord`.
***
```javascript
        // Check if at least query parameter is present.
        if (!documentID && !clubDiscordID && !clubName) return res.status(400).json({ message: 'Missing query parameters' });
```
This checks if one of the variables assigned above is present `if (!documentID && !clubDiscordID && !clubName)` and if all of the variables are not present AKA `undefined`, it would return the error Missing query `return res.status(400).json({ message: 'Missing query parameters' });`
***
```javascript
        // This search with OR statement will try to find one document that matches the criteria.
        const mongoOptions = {
            $or: [
            ]
        };
```
`mongoOptions` is created for searches with OR statment to try to find one document that matches the crtieria.
***
```javascript
        // Fill mongoOptions OR array with available options.
        if (documentID) mongoOptions.$or.push({ _id: documentID });
        if (clubName) mongoOptions.$or.push({ name: { $regex: clubName, $options: 'i' } });
        if (clubDiscordID) mongoOptions.$or.push({ discord: clubDiscordID });
```
This checks if any of the variables `documentID`, `clubName`, `clubDiscordID` is `defined` and if they are `push` it into `mongoOptions`.
***
```javascript
        // Check if guild Exists from provided options.
        const guildExist = await mongoCertificate.findOne(mongoOptions).select('name discord description joinworld requirements representatives');
```
This checks if the information provided in `mongoOptions` given corresponds with an exisitng Club Certificate's attribute and data.
***
```javascript
         // Empty reponse with status 200 when 'guildExist' is not found.
        if (!guildExist) return res.status(200).json();
```
This checks if the guild doesnt exist `if (!guildExist)` and if the guild does not exist, it will return an error that the guild is not found `return res.status(200).json()`.
***
```javascript
        // Reponse with status 200 with the document object for the guild.
        res.status(200).json(guildExist);
```
This sends the response with a success of finding the Guild Certificate and along with the data as well.
</details>


### [PATCH Method](https://github.com/Trove-Ethics-Alliance/API/blob/3b9b456a7e12ed5bc0564108ec29e91bf4c921e3/Routes/Restricted/Certification.js#L82)
| To Update a Certificate Document int the MongoDB Database |
| :--: |
<details>

```javascript
// Update certificate document.
router.patch('/certificate/guild', authJWT, async (req, res) => {

    try {
        // Find the guild in the certificate database by _id field.
        const guildExist = await mongoCertificate.findOne({ _id: req.body.id });

        // Empty reponse with status 200 when 'guildExist' is not found.
        if (!guildExist) return res.status(200).json();

        // Apply the updates received from the req.body to the 'guildExist' object.
        Object.assign(guildExist, req.body);

        // Save the modified document back to the database.
        await guildExist.save()
            .then(doc => {

                // Reponse with status 200 with the document object for the guild that has been updated.
                res.status(200).json({ message: `Successfully modified ${doc.name}'s Club Certificate.`, doc });
            });

    } catch (error) {
        new APIError(fileName, error, res);
    }
});
```
</details>

### [DELETE Method](https://github.com/Trove-Ethics-Alliance/API/blob/3b9b456a7e12ed5bc0564108ec29e91bf4c921e3/Routes/Restricted/Certification.js#L108)
| To Delete a Certificate Document in the MongoDB Database |
| :--: |
<details>

```javascript
// Delete a certificate document.
router.delete('/certificate/guild', authJWT, async (req, res) => {

    try {
        const documentID = req.body.id;

        // Check if at least query parameter is present.
        if (!documentID) return res.status(400).json({ message: 'Missing query parameters' });

        // Check if the ID query parameter is a valid MongoDB _ID object.
        if (documentID && !mongoose.Types.ObjectId.isValid(documentID)) return res.status(400).json({ message: 'Document ID is not valid.' });

        // Check if guild exists from provided options.
        const deleteGuildCert = await mongoCertificate.findOneAndDelete({ _id: documentID });

        // Empty reponse with status 200 when 'deleteGuildCert' is not found.
        if (!deleteGuildCert) return res.status(200).json();

        // Response when guild certificate is removed.
        res.status(200).json({ message: `Guild Certificate for '${deleteGuildCert.name}' deleted successfully` });

    } catch (error) {
        new APIError(fileName, error, res);
    }
});
```
</details>