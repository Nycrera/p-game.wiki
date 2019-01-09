## Auth Sequence
Authentication is done using a token that will be sent with each game data client sends.
This way all game data will be validated and also this could be used to differentiate multiple users from one IP address.

In fact, all this data should be sent over a secure protocol (Probably using SSL).
but I am quite worried how this will affect data size and presumably data transfer speed.
So, another approach is using the token as a symmetrical encryption key for both, encryption on the client side and decryption on the server side.
Since the token is sent over a secure protocol like HTTP.

To be able to determine the best approach some tests should be done. so *TODO HERE*

Here is an image of overall game protocol:

![Protocol image](https://raw.githubusercontent.com/Nycrera/p-game/23d5a70d01f3357511fe38b23118f778132eb0ff/Assets/auth-procedure.png)