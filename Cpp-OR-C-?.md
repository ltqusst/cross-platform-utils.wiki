C-language let you focus on the functionality rather than the way you providing such functionality.
the interface of C is simple and pure, not too much options are there, but the only option is almost as powerful as you can imagining.

C++, on the other way, is trying to give you thousands more choices for your choice. which is somehow confusing you actually.

when we doing fundamental functionalities like cross-platform-utils, we better involve UN-necessary complexity as less as possible.

for example, do not embedding IO service into thread for user, when you can provide a simple C function like epoll_wait.

## C++ better
when you try to provide an entity, even like epoll, the C++ way is better than C

## Callbacks
prevent callbacks in library, as all other APIs are trying to do, because user have no idea what context their callback is going to be executed in. instead we can provide blocking functions, let user create the context to do the callbacks. such kind of APＩ is more robust and easy to use. plus user is free to use their own way to do their job(by using callback or just throw jobs into queue for another thread to run).

so choose not to create our own context whenever possible.
