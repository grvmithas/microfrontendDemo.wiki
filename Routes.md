**Routing**

Its critical for MF that container route and child routes remain independent for local development, yet share the route transitions between them.

We use a callback to pass in the mount method to communicate container and child.

The mount method, exposed through child, excepts **onNavigate** from container and returns onParentNavigate to container so container can take  necessary route actions.

Also, child uses memoryrouter and parent uses browserrouter.


`const mount = (el, { onSignIn, onNavigate = () => { }, localHistory, initialPath }) => {
    console.log(localHistory, "localHistory")
    const history = localHistory || createMemoryHistory({
        initialEntries: [initialPath]
    })
    history.listen(onNavigate)
    ReactDOM.render(<App history={history} onSignIn={onSignIn} />, el)
    return {
        onParentNavigate({ pathname: nextPathName }) {
            console.log("on history Navigate", nextPathName)
            if (history.location.pathname !== nextPathName) {
                history.push(nextPathName)
            }
        }
    }
}`