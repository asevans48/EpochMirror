# examples

## Purpose

Worked examples that show users how to do real tasks. Each one follows a primary workflow from [01 — Scope](../docs/scope/01-scope.md) and matches an exit scenario in [05 — Roadmap](../docs/scope/05-roadmap.md).

Each example will hold a small dataset or a pointer to one, a model spec or build, and a walkthrough of the steps in the frontend.

## Planned examples

| Example | Shows | Phase |
|---|---|---|
| Start from home | Sign in, choose the repositories to follow, pick a model, see what is building and open an error at the point it failed | 2, repositories in Platform 2 |
| Setting up a shared server | Create the first administrator, turn on Google sign-in for one domain, require a second step, invite the team | Platform 3 |
| Linear regression, iteration by iteration | Build, train, step, watch the coefficients move, predict | 1 |
| Inside an MLP | Pause at a layer, read activations and gradients, snapshot, rewind | 1 |
| Bring your own model | Run an unmodified PyTorch model | 1 |
| Rescue a diverging run | Breakpoint on NaN, rewind, lower the learning rate on a branch | 2 |
| Laptop to cloud | Start a run locally, move it to a cloud GPU, step it there, let it park | Platform 1 |
| A retraining pipeline | New data triggers a pipeline; a gate fails; open the failed stage and step through it | Platform 2 |
| Gradient boosting, round by round | See each new tree and the error after it | Model 1 |
| Choosing between three models | Split once, train a logistic regression, a boosted model and an MLP, compare on the leaderboard, set the threshold | 2 |
| Too simple, too flexible | Create a grouped split, train boosted trees at several depths, open the tuning view, find the lowest validation error and the simplest setting within noise of it, then evaluate once on the test set | Model 1, the split in 2 |
| Ridge and lasso | Fit both on the same split, watch the lasso's coefficients reach zero as the penalty grows, and compare each with plain linear regression and the baseline | Model 1 |
| Forest or boosting | Train a random forest and gradient boosted trees on one split and see their validation error behave differently as trees are added | Model 1 |
| Inside a convolutional network | Pause on one image, look at each layer's feature maps, and see which regions moved the prediction | Model 1 |
| A recurrent network through time | Step a sequence one timestep at a time, watch the state and the gates, and on the backward pass see the gradient fade | Model 1 |
| Cross-validate and search | Five folds, a random search over depth and learning rate, adopt the best, see which features matter | Model 1 |
| Watching a model drift | Send in prediction records and later outcomes for a model used elsewhere; see input drift rise before performance falls; let drift trigger a retrain | Platform 2 |
| A rule of our own | Define a rule on recall for one segment, try it against last month, run it in observe mode, switch it on | 2 |
| A Markov chain of customers | Build a three-state chain, step it, read where customers end up and how long it takes, add rewards and see what each state is worth | Gym 1 |
| A grid world, solved and learned | Draw a small grid, solve it exactly a sweep at a time, then train a tabular agent and watch its table approach the exact values; make the grid slippery and see what changes | Gym 1 |
| Balancing a pole | Bring in a standard control environment, train an agent with a neural network over five seeds, pause at a timestep, rewind and try the other action | Gym 2 |
| Deterministic and stochastic, side by side | On a continuous-action environment, train one agent with a deterministic policy and one with a stochastic policy; evaluate both with exploration off | Gym 2 |
| A borrowed body | Bring a trained network in from the registry as the body of a value function, freeze it, and train a new head | Gym 2 |
| A first ranking in half an hour | Start an automatic comparison on a dataset with a budget, approve the plan, read the leaderboard with its ties, open the best run and continue it | Refine 1 |
| A search that stops early | Run 27 trials that are cut to 9 and then 3, see what was saved, and resume a trial that started slowly | Refine 1 |
| Finding a learning rate | Run the finder on a small convolutional network, start a one-cycle schedule at the suggested peak, and watch the rate used follow the plan | Refine 1 |
| Reading the mistakes | From a confusion matrix open the confident misses, look at the worst segment the product proposes, mark three wrong labels and retrain on the new dataset version | Refine 1 |
| Tuning a prompt | Write two versions of a prompt, run both over 140 cases, check the judge against your own grades, and read the cases that got worse | Refine 2 |
| Is it retrieval or the prompt? | Set up retrieval over a help centre, measure it alone, sweep the number of passages, and see where each failing answer went wrong | Refine 2 |
| A third of the size | Quantise a classifier, see it lose accuracy, measure sensitivity by layer, keep three parts at higher precision and get it back | Refine 3 |
| A smaller student | Distil a model a quarter the size of its teacher and compare it with the same student trained on labels alone | Refine 3 |
| Ready to promote | Complete the card the product drafted, read the results by age band against the project's limit, run safety checks against the parent, and let the gate decide | Refine 4 |
| What mattered in the search | Run a learning search over three settings, read why each trial was chosen, see that one setting accounts for half the variation, and narrow the next study to it | Refine 5 |
| One fraud in a hundred | Train on payments where 1.2% are fraud, try class weights, calibrate the probabilities, enter what a miss and a review cost, and save the threshold that costs least | Refine 5 |
| Where the time goes | Profile a slow run, find it waiting for data for nearly half of each iteration, add loader workers, then try mixed precision on a branch | Refine 5 |
| Where a concept lives | Label two hundred sentences as formal or not, probe every block of a small language model, steer along the direction, and watch coherence fall when pushed too far | Refine 6 |
| An image out of noise | Step a small diffusion model one denoising step at a time, then branch from an early step and a late one | Model 2 |
| Ask which model to use | From the question box, ask which model fits a dataset; read the sources; open the new-run form filled in; start the run | Assistant 1 |
| Choosing the assistant's models | Connect a self-hosted model, run it against the tool-call check set, give tool calls to one model and answers to another | Assistant 1 |
| Ask the documentation | Ask how to do something in your own words; read the passages that were brought in and their scores; see what happens when the documentation does not cover it | Assistant 1 |
| Let the assistant rescue a run | Plan first; then approve a rewind and a lower learning rate on a new branch; undo it from the conversation | Assistant 2 |
| CI/CD set up by an agent | Describe the retraining you want; the pipelines agent drafts the pipeline, triggers and gate; review it in the editor; approve the first run | Assistant 3 |
| What did that cost? | Connect a cloud target and watch its prices arrive; add the rack as a fixed cost; see the estimate before a run; find the run on the billing dashboard by day and by hour, by tool and by service; set a budget | Platform 1, budgets in Platform 3 |
| Estimate against the bill | Connect a cloud provider's billed amounts; see last month estimated and billed side by side; find the machine that was started by hand | Platform 3 |
| When the data changes | A new dataset version drifts; the dashboard warns; a data gate stops the retrain | Platform 2 |
| Chat, token by token | Pause a reply inside a block and inspect attention | Model 2 |
| An LLM from the ground up | Train a tokeniser, define the architecture, pretrain, chat with snapshots along the way | Model 2 |
| Fine-tune by replacing the head | Strip the head, add layers, freeze the rest, train, chat | Model 3 |
| New deep layers in a pretrained LLM | Insert blocks, confirm output is unchanged, train only the new blocks | Model 3 |
| LLM into classifier | Build a chain, step stage by stage, drill into a stage | Model 4 |
| An online learning layer | Attach to a trained model, send feedback, step one update, roll back | Model 4 |
| A bandit on an LLM layer | Tap a layer, define four actions, send rewards, step a decision and read each action's expected reward and uncertainty | Model 4 |
| Base against fine-tuned | Step two models in lockstep and find where they diverge | Model 4 |
| When a new layer will not train | A failure rule trips; a tuning study finds settings that work | Model 5 |

## Status

Not started.
