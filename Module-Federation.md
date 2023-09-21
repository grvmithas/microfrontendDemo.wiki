**Key notes:**

1. MF has a container and multiple childs apps
2. module federation used for MF setup.

child MF: the below config can be used to share code in prod and dev both, only diff being the public path
`  new ModuleFedrationPlugin({
            name: 'auth', //module name
            filename: 'remoteEntry.js', // exposed module file bundle
            exposes: {
                './AuthApp': './src/bootstrap' //exposed code
            },
            shared: deps // shared dependencies
        })`
dev public path:   
 ` output: {
        publicPath: 'http://localhost:8082/'
    },`

prod public path: its relative assuming all the MF will be hosted in same CDN (amazon cloudfront in our case)

` output: {
        filename: '[name].[contenthash].js',
        publicPath: '/auth/latest/'
    },`

