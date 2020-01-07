# Ask The Oracle Alexa Skill Setup Instructions

The Ask The Oracle Alexa Skill provides read access to your personal Ask The Oracle Google Sheet. Follow the instructions below to get started.

Prerequisites:
   * An Alexa compatible device
   * A free Google account
   * A desktop web browser (recommended over mobile)

Ask The Oracle setup instructions:
1. Enable the "Ask The Oracle" skill in the Alexa mobile app or on your Alexa device by saying "Alexa, start Ask The Oracle".  If Alexa asks if you would like to enable, tell her "yes". When the skill is enabled Alexa should respond with "What question would you like to ask the Oracle?". Just say "Alexa, exit" and complete the rest of the instructions below.
2. Create your personal "Ask The Oracle" Google sheet:
   * Navigate to the "Ask The Oracle Template" Google sheet: https://docs.google.com/spreadsheets/d/1Qi0cP5YQ3BEPfDEH46kfKOp3z5Wjh-jDH12adRjjKmk
   * Click: File > Make a Copy, then type a name that you want to use for the sheet and click "OK"
   * After your copy of the sheet loads, click: Tools > Script Editor
   * Follow the steps at the top of GetAnswer.gs code file.
3. After you have the API URL from the previous step, create a yellkey short URL:
   * Navigate to yellkey: https://www.yellkey.com
   * Paste the URL in the "full url" textbox then click "generate yellkey"
   * Make a note of the single pronounceable key word that will display below the button. This is your temporary key word that will be used to connect Alexa to your Google sheet. The key word will expire after 5 minutes.
4. Now that you have your temporary API URL key word we can connect your Ask The Oracle Google sheet to your Alexa account:
   * Tell Alexa: "Alexa, ask Ask The Oracle to setup"
   * Alexa will ask "What is your API URL key word?". Respond by clearly stating the key word that was generated from yellkey.
   * Alexa will respond asking for your passphrase. Speak the passphrase that you entered in the Google sheet code from step 1.
   * Alexa will respond "The API URL has been set"
5. Alexa should now be connected to your Ask The Oracle Google sheet. Do a simple test.
   * Try it out by telling Alexa: "Alexa, Ask The Oracle who is the Oracle?"
   * Navigate to the Ask The Oracle Google sheet and add or change any questions you like. You can also share the sheet with others so they can add their own questions and answers.
   * Optional: Edit the options in the Google Sheet "Settings" tab to further customize responses.
