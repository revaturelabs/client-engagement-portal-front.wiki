* When you unmap a batch from a client, it does not update on the front-end. It updates on the backend.
* Sometimes erases user state on refresh and logout to not show User's name in nav-bar.
* Will persist on the Loading component if an unauthorized user tries to access /admin or /home.