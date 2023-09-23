1. CustomEvents: to pass data to/from Microfrontends when props/callback is not viable option. Good option if we need to dispatch data from child to container/other child microfrontend.


Listener in container

`   const handleCartClosed = (event) => {
            // Handle the cart closed event

            console.log("event.detail.open", event.detail)
            setIsMiniCartLoaded(event.detail.open)
        };

        window.addEventListener('cartClosed', handleCartClosed);

        return () => {
            window.removeEventListener('cartClosed', handleCartClosed);
        };`


dispatch custom event

`   const cartCloseEvent = new CustomEvent('cartClosed', { detail: { open } });
        window.dispatchEvent(cartCloseEvent);`