## Assumptions
- This test will be run with alice@ and bob@ running with the localhost xmpp server

### Before running test (online version)
- Start Pidgin:
  - Enable alice@ and bob@
  - Shut down Pidgin
- Remove all files starting with otr4. in the Pidgin configuration directory (defaults to ~/.purple).

## Running the test
- Start Pidgin
- Stop Pidgin
- **Ensure** the following files are created in the Pidgin configuration directory (defaults to ~/.purple).
    - otr4.client_profile
    - otr4.exp_client_profile
    - otr4.exp_prekey_profile
    - otr4.forging_key
    - otr4.prekey_messages
    - otr4.prekey_profile
    - otr4.private_key
<br>

- Start Pidgin
- Double click on "bob@localhost" to open a conversation window with Bob
- Click the "OTR" menu
- **Ensure** that "Start private conversation" is enabled, while "End private conversation" and "Authenticate buddy" are not enabled
- Click on "Start private conversation"
- **Ensure** that it says "Attempting to start a private conversation" in the conversation window with bob@
- **Ensure** that it says "Unverified conversation started." in the conversation window with bob@
- Type "Hello, Bob" and press enter.
- **Ensure** that the message shows up in the conversation window with bob@
<br>

- Switch to bob's conversation window with alice@
- **Ensure** that it says "Unverified conversation started".
- [//Review](https://github.com/otrv4/pidgin-otrng/issues/88#issuecomment-427962188) **Ensure** that it says "The privacy status of the current conversation is
  now: Unverified"
- **Ensure** that the "Hello, Bob" message shows up in that window
- Type "Oh, hi Alice" and press enter.
- **Ensure** that the message shows up in the conversation window with alice@
- Switch to alice's conversation window with bob@
- **Ensure** that the "Oh, hi Alice" message shows up in that window
<br>

- Switch to bob's conversation window with alice@
- **Ensure** that the "Oh, hi Alice" message shows up in that window

- **Ensure** that the "Oh, hi Alice" message shows up in that window

* I check that I have the correct persisted values: client profile, prekey profile, private key, forging key, prekey messages, fingerprints, and shared prekey file.
* I open pidgin with the otr-ng plugin enabled.
* I activate my account and enter my password (if needed)
* I successfully log in
* When I log in, either prekey messages get published or a message says that we have enough prekey messages
* I click over a peer to whom I want to have a conversation with: a conversation window pops up
* When I click on the OTR button and the other participant is online, an OTR conversation is started by saying: "Attempting to start a private conversation" and "Private conversation started."
* I am able to send encrypted messages
* The other participant is able to receive my message and send messages as well