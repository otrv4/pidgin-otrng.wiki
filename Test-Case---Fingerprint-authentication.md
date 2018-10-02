Assumptions:
- This test will be run with alice@ and bob@ running with the localhost xmpp server

Before running test:
- Start Pidgin:
  - Enable alice@ and bob@
  - Shut down Pidgin
- Remove all published values in prekey server.
- Remove all files starting with `otr4.` in the Pidgin configuration directory (defaults to `~/.purple`). 
- Remove any entries in the `otr.fingerprints` file (in the Pidgin configuration directory) that is for alice@ or bob@
- Make sure the XMPP server, otrng prekey server and XMPP prekey server are running

Running the test (online version):
- Start Pidgin
- **Ensure** that you see (in the console output) (the order will vary)
  - "Prekey Server: we have 0 prekey messages stored." two times
  - "Prekey Server: Publishing prekey messages." two times
  - "Prekey Server: received success" two times
- Double click on "bob@localhost" to open a conversation window with Bob
- Click the "OTR" menu
- **Ensure** that "Start private conversation" is enabled, while "End private conversation" and "Authenticate buddy" are not enabled 
- Click on "Start private conversation"
- **Ensure** that it says "Unverified conversation started." in the conversation window with bob@
- Type "Hello, Bob" and press enter.
- **Ensure** that the message shows up in the conversation window with bob@
- Switch to bob's conversation window with alice@
- **Ensure** that it says "Unverified conversation started".
- **Ensure** that the "Hello, Bob" message shows up in that window
- Type "Oh, hi Alice" and press enter.
- **Ensure** that the message shows up in the conversation window with alice@
- Switch to alice's conversation window with bob@
- **Ensure** that the "Oh, hi Alice" message shows up in that window
- Press the "OTR" menu, and then "Authenticate buddy"
- Change the dropdown to the "Manual fingerprint verification" option
- **Ensure** that you see 14 groups of 8 hexadecimal characters for alice@ and another for bob@
- Copy the fingerprints to a temporary text file outside of Pidgin
- Switch the "I have not" dropdown to say "I have"
- Press the "Authenticate" button
- **Ensure** that a new message saying "The privacy status of the current conversation is now: Private" has appeared in your window
- Press the "OTR" menu
- **Ensure** that the "Authenticate buddy" option has been replaced with "Reauthenticate buddy"
- Switch over to bob's conversation window with alice@
- **Ensure** that no message has shown up in that conversation window
- Press the "OTR" menu
- **Ensure** that the "Authenticate buddy" option is still available there
