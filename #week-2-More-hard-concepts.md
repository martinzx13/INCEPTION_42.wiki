So, after read this concepts, and try to understand it, I reach the point of start working, the most though part, as I did not even know how to start, because none of the things that I have read before make sense for me.

So, I start with the NGINX and the TLSv1.2 and TLSv1.3 which does not make sense at the beginning. The real question was Why I need to set up this? and also how can this be integrated with the other services. 

So as before if you are not familiar with this concepts, we need to start again from scratch form zero to hero with this concepts, to start the project. 

1. NGINX

**NGINX **_(pronounced "Engine-X") _is a powerful, open-source web server that can also function as a reverse proxy, load balancer, and HTTP cache. It's known for its high performance, stability, rich feature set, simple configuration, and low resource consumption. NGINX is commonly used to serve static content, handle multiple requests efficiently, and improve the performance and reliability of web applications.

TLSv1.2 and TLSv1.3

TLSv1.2 and TLSv1.3 are versions of the TLS protocol. Here's a brief overview of each:
TLSv1.2

    Released: August 2008

    Features:

        Support for stronger ciphers and more secure hash functions.

        Improved flexibility and performance over earlier versions.

        Widely adopted and supported by most modern browsers and servers.

TLSv1.3

    Released: August 2018

    Features:

        Simplified handshake process, reducing the number of round trips needed to establish a secure connection.

        Enhanced security by removing outdated and insecure cryptographic algorithms.

        Faster and more efficient than TLSv1.2, with lower latency.

        Improved privacy by encrypting more parts of the handshake process.

Key Differences Between TLSv1.2 and TLSv1.3

    Performance:

        TLSv1.3 is faster due to a simplified handshake process, requiring fewer round trips to establish a secure connection.

    Security:

        TLSv1.3 removes support for older, less secure cryptographic algorithms and ciphers, making it more secure than TLSv1.2.

        More parts of the handshake process are encrypted in TLSv1.3, enhancing privacy.

    Compatibility:

        TLSv1.2 is widely supported by most modern browsers and servers.

        TLSv1.3 is newer and supported by the latest browsers and servers, but may not be available on all older systems.

So, with this information then what we have to do?. How all off this parts start to make sense in the project itself.

What I thinks so far is that we have to set step by step some services, and put all together, which at the beginning does not make sense, because we can set up one service with all included, but We will start to cook all together so it will start to make sense.

But then rise a question what is Daemon ? 
What is a Daemon?

    Daemon: In Unix-like operating systems, a daemon is a background process that runs continuously, typically to handle system or service tasks. Daemons usually don't have a direct interaction with users but provide essential services (like web servers, database servers, etc.).