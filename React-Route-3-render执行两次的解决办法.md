`
class App extends React.Component {
    /**
     * Avoid to involke the render method twice
     * 注释掉，因影响路由的goBack
     * @param nextProps
     * @param nextState
     * @returns {boolean}
     */
    shouldComponentUpdate(nextProps, nextState) {
        return (this.props.router.location.action === 'PUSH');
        //return (this.props.router.location.action === 'PUSH' || this.props.router.location.action === 'POP');
    }

    render() {
        return (
            <div>
                {this.props.children}
            </div>
        );
    }
}
`