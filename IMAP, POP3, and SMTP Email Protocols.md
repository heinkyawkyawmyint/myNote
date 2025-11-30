# Difference Between IMAP, POP3, and SMTP Email Protocols

Three main parties are involved in transferring an electronic message: the sender, the recipient, and the email server. The email goes from the sender to the mail server, which then lets the recipient get the message. 

What is the role of email protocols here? They establish connections between transferring parties. So, one protocol is needed to send, and one – to receive. 

## What is an email protocol? 
An email protocol is a combination of principles and rules that make it possible to transfer messages between different servers, machines, and email clients. It creates standards that messages should follow to reach the recipients in their original state. 

For example, when you send an email from Gmail client to someone with Outlook address, you expect all the attachments and body elements to be present when they view your email. This is true whether they use Apple Mail, Microsoft Outlook, or Thunderbird clients to access their inbox. 

Email protocols also determine how messages should be sent and accessed, what format they should have, and what structure should the connection follow. 

## SMTP – a standard protocol to send emails
**What is SMTP?**
Simple Mail Transfer Protocol (SMTP) establishes how the message gets from the sender to the email server. Also, it is used by a mail transfer agent (MTA) to deliver emails between servers. This process is called mail relaying (or SMTP relay). 

SMTP is only meant for sending email messages. 

![alt text](image.jpg)

**How SMTP works**
SMTP workflow consists of commands sent by the SMTP client and corresponding replies by the SMTP server. 

Default SMTP commands are text-based, such as HELO, MAIL FROM, and others. Sometimes you might encounter extended SMTP (ESMTP) commands such as EHLO, STARTTLS, etc. 

Replies are represented by numeric completion codes (for example, 220, 250, 354, and so on). For more on SMTP commands and response codes, read our dedicated blog post.

Any SMTP conversation consists of three stages:

    SMTP handshake – The SMTP client establishes a TCP connection with the SMTP server. Once the server replies with 250, the handshaking starts. The stage ends when the server confirms the recipient’s address.
    Email transfer – Code 354, as a response to the DATA command, launches the transfer of the email. Once the server gets a final dot, the message is transferred. 
    Termination – Client and server say goodbye to each other using the command QUIT and code 221, respectively. 

**SMTP ports**

    25

This is a standard port for relaying messages between email servers. Cloud hosting providers and many email clients (Gmail, Microsoft Outlook, Mozilla Thunderbird, etc.) block port 25 to prevent spam. They usually prioritize secure connections like 587 or 465.

    465

465 is not an RFC-compliant port. It was meant for the SMTPS encryption and authentication wrapper over SMTP. IANA registered 465 as an SMTP port, but it has never been recognized as an official SMTP transmission or submission channel. 

Later on, port 465 became obsolete and was revoked in favor of STARTTLS wrapper over SMTP. Nevertheless, today many servers still use SMTPS and maintain 465.

    587

A default SMTP port 587 is the option to submit an email for routing. TLS encryption ensures the secure submission of the email. Almost all mail servers support 587.

    2525

It is not an official SMTP port, but almost any email service provider supports it. 2525 is secured similarly to 587 and is often used in lieu of it. So, if the use of the default SMTP port causes some trouble, try 2525.

## IMAP4 and POP3 – protocols to receive emails
Once the email knocks at the mail server’s door, either IMAP or POP3 will be used to retrieve it. Both of these servers are message accessing agents (MAAs). 
**What is IMAP?**

Internet Message Access Protocol (IMAP) is a communication standard for accessing emails. Today, its fourth version is in use, hence the name IMAP4. 

IMAP stores emails on a remote server and downloads them on demand when the recipient opens them. So, the IMAP protocol gets access to the email from any device or location if authorized. This allows for email synchronization, which is why IMAP is the go-to option for most email service providers. 

**How IMAP works**

Here is the basic flow of the IMAP client/server interaction: 

    A recipient’s mail client connects to the server the message is stored on
    The recipient can see the message headers of all the emails on the server
    If the recipient chooses a particular message to read, IMAP downloads it on demand.
IMAP ports

    143 – A default IMAP port without encryption
    993 – A secured SSL/TLS port used by most email service providers. It is often called IMAPS. 

**What is POP3?**

Post Office Protocol 3 is a simpler way to access mailboxes. We use its third version – that’s why it’s called POP3. Users love this protocol for its low dependency on Internet connections. 

POP3 protocol downloads emails from the server to the local computer, so you can read them even offline. The server deletes messages once they are retrieved. This is the default and common setting, but there is the option to enforce a site policy regarding email retention on the server. 

At the same time, even if the POP3 client contains configuration options to store email, the server won’t support such an action. 

**How POP3 works**

POP3 connection consists of four steps: 

    The client connects to the server (AUTHORIZATION State)
    The client retrieves new emails (TRANSACTION State)
    The server deletes the stored messages (UPDATE State)
    The client disconnects from the server

**POP3 ports**

    110 – A default POP3 port without encryption
    995 – A secured SSL/TLS port that is often referred to as POP3S.


### IMAP or POP3 – which protocol should I choose? 

At first, we were considering making a table with a comparison of the pros and cons of IMAP and POP3. But this idea proved untenable since different users would have different demands in terms of the email protocol standards. So, we decided to set it up this way instead.

Pick IMAP4 if: 

   -  you need access to mail from different devices 
   -  you need to organize your mail in folders or some sort of hierarchy
   - you have unlimited server storage space
   - you have a constant and stable Internet connection
   - you need fast access to your mail

Pick POP3 if: 

   - your internet connection is unstable or even unavailable
   - you prioritize privacy over accessibility and prefer to store emails on the local machine
   - you’re the only person with access to your email account and use a single device for that purpose

