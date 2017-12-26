C-language let you focus on the functionality rather than the way you providing such functionality.
the interface of C is simple and pure, not too much options are there, but the only option is almost as powerful as you can imagining.

C++, on the other way, is trying to give you thousands more choices for your choice. which is somehow confusing you actually.

when we doing fundamental functionalities like cross-platform-utils, we better involve UN-necessary complexity as less as possible.

for example, do not embedding IO service into thread for user, when you can provide a simple C function like epoll_wait.

