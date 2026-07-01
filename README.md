# react-episode-11
Episode 11:  handling and manipulate data using state, props, and other powerful React techniques.

- higher order component
    - higher oder component is a function that takes a component inside and returns a component

- controlled and uncontrolled component
- lifting the state up
- props drilling
    - drilling the props from parent to child to child.
    - passing data from parent to till child
    - drilling it till down bringing up to the bottom
    - this will give problem when data mentainance
- useContext
    - create context by using createContext()
    - access by using useContext()
    - in class basded component useContext hook is not available so accessing will be differ
        - take created context
            <UserContext.Consumer>
                {({loggedInUser}) => <h1>{loggedInUser}</h1>}
            </UserContext.Consumer>
    - Provider 
        <UserContext.Provider value={{loggedInUser: 'Shruti'}}></UserContext.Provider>
    - context is a global space and can provide the whole app info with context and can override value

