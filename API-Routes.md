# Public Routes
Public Routes are... fill in this part

# Restricted Routes
Restricted routes are routes that need... fill in this part

## [Certification](https://github.com/Trove-Ethics-Alliance/API/blob/master/Routes/Restricted/Certification.js)

### [POST Method](https://github.com/Trove-Ethics-Alliance/API/blob/3b9b456a7e12ed5bc0564108ec29e91bf4c921e3/Routes/Restricted/Certification.js#L13)
<details>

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
</details>

### [GET Method](https://github.com/Trove-Ethics-Alliance/API/blob/3b9b456a7e12ed5bc0564108ec29e91bf4c921e3/Routes/Restricted/Certification.js#L43)
<details>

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
</details>

### [PATCH Method](https://github.com/Trove-Ethics-Alliance/API/blob/3b9b456a7e12ed5bc0564108ec29e91bf4c921e3/Routes/Restricted/Certification.js#L82)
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
