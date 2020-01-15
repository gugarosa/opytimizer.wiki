Every code starts with some imports, correct?

```
import numpy as np
from opytimizer import Opytimizer
from opytimizer.core.function import Function
from opytimizer.optimizers.fa import FA
from opytimizer.spaces.search import SearchSpace
```

We want to optimize things, right? So you can define whatever your desires are. In this case, we will use a simple x^2, where x is a vector of n variables. With an objective function, we can create a Function class.

```
def sphere(x):
    y = x ** 2

    return np.sum(y)

f = Function(pointer=sphere)
```


With these basics defined, let us instantiate the next two required classes. We will need a search space to fit all of this stuff, right? We need the number of agents, number of variables, number of iterations, and lower and upper bound for each variable (they have to be a list of 'n_variables' size).

```
n_agents = 20

n_variables = 2

n_iterations = 1000

lower_bound = [-10, -10]
upper_bound = [10, 10]

s = SearchSpace(n_agents=n_agents, n_iterations=n_iterations,
                n_variables=n_variables, lower_bound=lower_bound,
                upper_bound=upper_bound)
```

So, we have a function, a search space, but what is missing? Yes! We want to optimize so that we will need an optimizer.
Remember that every optimizer might have some initialization parameters.

```
hyperparams = {
    'alpha': 0.5,
    'beta': 0.2,
    'gamma': 1.0
}

p = FA(hyperparams=hyperparams)
```

Finally, we can plug everything into your tasker, Opytimizer. With this class in hand, send a start command to initiate the optimization smoothly.

```
o = Opytimizer(space=s, optimizer=p, function=f)

history = o.start()
```

Notice that we have a history returning from the Opytimizer? It is optional! Nevertheless, hey, there is vital historical information from the optimization task; it might be necessary. So, let us see it!

```
print(history)
```

Moreover, there you go! Just sequentially put this instruction in a single file and run it. You can also get the file in ```examples/applications/single_objective_optimization.py```. Stay focus, and you should be ready for everything.