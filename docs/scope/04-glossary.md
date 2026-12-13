# 04 — Glossary

Status: Draft for review
Last updated: 2026-12-12

These terms have one meaning across all documents, module READMEs and, later, the code.

| Term | Meaning |
|---|---|
| Account | A person's identity in the installation: how they sign in, their second step, their sessions. |
| Act mode | The assistant's mode in which it proposes actions, one at a time, for the user to approve. |
| Action | A choice. For a bandit layer, one of its options, also called an arm. In the gym, what an agent does at a timestep. |
| Activation patching | Copying an activation from one run of a model into another run on a different input, one layer and position at a time, to find which carry what made the two outputs differ. |
| Adapter | A small trainable module attached to an existing model so that fine-tuning changes the adapter and leaves the original weights fixed. Not the same as a framework adapter. |
| Address | A stable name for one component of a model: a layer, a parameter, or an activation at a layer's input or output. Inside a chain, the stage name comes first. |
| Adjustment (price) | A team's correction to a fetched list price for a service, for a negotiated rate or discount. |
| Agent (assistant) | One part of the assistant with its own instructions and its own tools: the router, the model builder, the pipelines agent, the models and setup agent, the documentation agent. Not the runner's `agent` component, which is the runner's connection to the server. |
| Agent (gym) | A learner that acts in an environment and improves from the rewards it receives. Not an assistant agent, and not the runner's `agent` component. |
| Aggregate (billing) | The period each bar and table column covers on the billing dashboard: hour, day, week, month or year. |
| Approval setting | A user's choice, for each class of tool, of whether the assistant must ask first. One class always asks. |
| Artifact | A stored file produced by a run or pipeline: a snapshot, an exported model, an evaluation output, a log. |
| Artifact store | Where artifacts are kept: local disk in single-machine mode, object storage otherwise. |
| Assistant | The chat helper reached from the question box on every screen. It is a set of agents that answer questions about the user's work and propose actions. Not the playground, where a user chats with their own model. |
| Assistant task | One kind of work an agent asks of a model, which can be given to its own model: route, answer, call tools, plan, advise, diagnose, draft, summarise, score documentation. |
| Augmentation | Varied copies of training examples, such as an image shifted or rotated. Applied to training data only, previewed before training, and replayed exactly from a seed. |
| Automatic comparison | A study that runs the model catalogue's suggested models, each with a small search, inside one budget of time and cost, and ranks the best of each on the leaderboard. It never uses the test set. Deliberately light: it is not a full automatic machine learning system. |
| Backend | The server application together with the runners it launches. One of the two applications. |
| Bandit layer | An online learning layer that is a neural linear bandit. |
| Baseline (gym) | A return to read others against: a random policy's, and the best possible where it can be computed. |
| Baseline (model) | The simplest prediction for a task: the average for regression, the most common class for classification. On every leaderboard, so that a model's score has something to beat. |
| Batch-size finder | A short trial on a branch that finds the largest batch that fits in memory and the throughput at each size. |
| Behaviour change | The share of predictions on a fixed reference set that differ between two versions of a model. |
| Bias | Error from a model too simple to capture the pattern. Training error and validation error are both high and close together. |
| Billed amount | What a provider reports it charged, brought in and shown beside the estimate. Arrives later than the usage. |
| Billing account | An account with an outside service that is charged for usage, with the projects that charge to it. |
| Billing period | The monthly period budgets and forecasts run over, starting on a day the team sets. |
| Block | One repeated unit of a transformer: an attention part and an MLP part, each adding its result to the residual stream. |
| Boundary | A point where a run can pause with consistent state, for example between two layers or between two iterations. |
| Branch | A new path on the timeline that starts from a snapshot and diverges from the original run. |
| Breakpoint | A rule that pauses a run when it reaches a location, when an event occurs, or when a condition holds. |
| Budget | An amount for a billing period, set on the installation, a project, a tool, a service, a billing account or a user, with alerts on the way and an action at the limit. |
| Build | A complete, reproducible definition of a job: code reference, model spec, dataset version, environment image, parameters and resource needs. |
| Bypass | Letting the residual stream pass a layer unchanged, to compare the output with and without that layer. |
| Calibration | How well a model's probabilities match what happens: of the cases given 0.2, about one in five should be positive. Corrected by a fitted calibration step kept with the model. |
| Calibration data | Sample inputs a quantisation method uses to set its ranges. Never the test set. |
| Case | One row of an evaluation looked at on its own: the input, what the model produced, and what was expected. In the error browser, a row, image or text. In a prompt evaluation, the values for a prompt's variables with the answer and its grades. |
| Chain | Models connected so that the output of one feeds the next. Not a Markov chain. |
| Check set | For one assistant task, a fixed list of requests with known good results, used to try a model before assigning it. |
| Chunk | A piece of a document, of a chosen size and overlap with its neighbours, that is embedded and retrieved as one passage. |
| Class weights | A remedy for a rare class in which mistakes on it count for more in the loss. Probabilities run high afterwards. |
| Compression | Making a trained model smaller or faster by quantisation, pruning or distillation. Each produces a new model version whose parent is the original. |
| Compute provider | The server component that knows how to start and stop runners on one kind of compute target. |
| Compute target | A place a job can run: local, container, virtual machine or cloud. |
| Concept change | The relationship between inputs and outcome moving, so that a model is less right on inputs that look the same. Read from performance falling while inputs are steady. |
| Concept probe | A small linear classifier trained on a layer's activations to test whether a concept can be read from them, always shown beside a control. Not the same as a probe, which reads values. |
| Connection | One language model the assistant may use: an OpenAI-compatible endpoint for a self-hosted model, or a hosted provider. Marked local or external. |
| Contribution | What one layer added to the residual stream: its size, the outputs it pushed towards or away from, and its effect on the output chosen. |
| Cross-validation | Dividing data into k folds and making k runs, each holding out one fold, to measure a model more reliably. |
| Cursor | A run's exact current position, in every unit that applies: epoch, iteration, phase, layer, token, stage. |
| Dashboard | A screen that shows the state of many things at once: health, statuses, key measures and charts. |
| Dataset profile | A summary of a dataset computed when it is registered: per column, its type, share missing, range and distribution. |
| Decision | One choice made by a bandit layer for one input. A step unit. |
| Decision log | The stored record of a bandit layer's inputs, actions, drawn values and rewards. |
| Decoded prediction | The output the model would give if it stopped at a chosen layer, found by passing that layer's state through the head. Known in research as the logit lens. |
| Denoising step | One step of a diffusion model's generation, in which a little noise is removed from the sample. The step unit for a diffusion model. |
| Dependence curve | For a tabular model, the prediction as one feature varies: the average over the data, and curves for individual rows. |
| Detail profile | For a model family: the default step unit, the summary shown at each step, and the finer and coarser units available. |
| Deterministic | Said of three things, kept apart: an environment whose next state follows from the state and action alone; a policy that gives one action for each observation; a run that does exactly the same again when replayed. |
| Diffusion model | A model that generates by starting from noise and removing it over many denoising steps. |
| Discount | How much less a reward counts for each step it lies in the future. A number between 0 and 1. |
| Distillation | Training a smaller model, the student, to match the outputs of a larger one, the teacher. |
| Documentation index | The product's documentation split into passages and indexed by words and by meaning, so that the passages relevant to a question can be found. |
| Drift | A change over time against a reference. For data, in a distribution. For a model, in its inputs, its outputs, its performance, its behaviour between versions, or its internals. |
| Embedding model | A model that turns a text or other item into a vector, so that similar items are near each other. Used by a retrieval set-up. |
| Environment (gym) | The world an agent acts in. It receives an action and returns an observation, a reward, and whether the episode has ended. Not an environment image. |
| Environment image | A container image holding the runner, the framework, the dependencies and the user's code. Not an environment in the gym. |
| Episode | One attempt by an agent, from a start until the environment ends it or a time limit cuts it short. |
| Error (home) | Something that stopped: a failed run, build, pipeline stage or gate, a lost run, a repository that could not be read. Shown grouped on the home screen. Not an alert, which is a status that worsened. |
| Error browser | The view of an evaluation as cases: what the model got wrong, ordered worst first, with filters, proposed segments and labels that are probably wrong. |
| Estimated spend | Metered usage multiplied by the price in force at the time. Not the provider's invoice. |
| Exact method | A method that computes values or a best policy from an environment's known probabilities, without learning from experience. |
| Experiment report | A document assembled from chosen runs and studies: the question, what was tried, the results and a conclusion. Its figures are references to recorded values and link to them. |
| Explanation | For one prediction, how much each input feature pushed the result up or down. |
| Exploration | Choosing an action to learn about it, when another action has the better current estimate. In the gym it is kept separate from the policy and switched off for evaluation. |
| External connection | A connection to a model outside the team's own network. What may be sent to one is set per project. |
| Failure rule | A health rule whose action is to pause the run, such as one for a diverging loss. It can start a tuning study. |
| Feature importance | How much a model relies on each input feature overall. |
| Feature map | The output of one filter of a convolutional layer for one input: an image showing where that filter's pattern was found. |
| Filter | The small pattern a convolutional layer slides over its input. Also called a kernel. |
| Fitted preprocessing | Steps such as scaling or encoding whose values are learned from the training data and must be applied identically at prediction. |
| Fixed cost | A cost that does not depend on use, such as shared hardware, added by the team with an amount and a period. The team chooses how it is spread. |
| Flexibility | How closely a model can follow its training data. The catalogue names the parameters that control it for each model, and which direction is more flexible. |
| Fold | One of the k parts in a cross-validation. |
| Forecast (spend) | Projected spend to the end of the billing period, from spend so far and the recent pace. |
| Found in the top k | The share of cases for which a relevant passage is among the first k passages retrieved. The measure of retrieval on its own. |
| Framework adapter | The runner component that connects EpochMirror to a specific framework such as PyTorch or scikit-learn. |
| Frontend | The React web application. One of the two applications. |
| Function approximator | The model that stands in for a table of values or a policy: a linear model on features, or a neural network. An ordinary model in the product. |
| Gate | A pipeline check that must pass for the pipeline to continue. In an LSTM or GRU, a gate is a different thing: a learned control on how much the state forgets, takes in or gives out. |
| Grader | What decides whether an answer passes: a rule, overlap with an expected answer, a judge model, or a person. |
| Gradient accumulation | Adding up the gradients of several batches before one optimiser update, to act as a larger batch than memory allows. An iteration remains one update. |
| Gradient clipping | Limiting the size of the gradient at each training step, by its overall size or value by value. The product records the size before clipping and whether each step was clipped. |
| Graft | Copying weights from an address in one model to a compatible address in another. |
| Greedy | Always taking the action currently rated best, or a stochastic policy's most likely action. |
| Group column | A column a project names as defining groups of people, by which results are broken down. It need not be a feature of the model. |
| Grouped split | A split in which all rows that share a value, such as one customer's, are kept in the same set. |
| Gym | The area of the product for reinforcement learning: environments, Markov chains and agents. |
| Gymnasium interface | The standard way a reinforcement learning environment is written: reset it, then give it actions and receive observations, rewards and endings. Environments are brought into the product through it. |
| Hand-over | One agent passing the conversation to another, with a summary of what was done. |
| Head | The final layers of a model that turn its internal representation into its output. Replaced during typical LLM fine-tuning. |
| Health rule | A signal, a warning limit, a failing limit, a window, a warm-up and an action. A failure rule is a health rule whose action is to pause the run. |
| Health status | Healthy, warning, failing or unknown, always shown with a reason. Runs, pipelines, model versions, data and the system each have one. |
| Health strip | Beside each layer in a network's overview: the size of its activations, the share of its units that are inactive or stuck, the gradient reaching it and the size of its last update. |
| Held-out part | The part of an evaluation set of cases that is kept out of prompt tuning and used for the figure at the end. Protected like a test set. |
| Hidden state | What a recurrent layer carries from one timestep to the next. |
| Home | The screen a user arrives at after signing in: models from their chosen repositories, errors, and what is building, across all their projects. |
| Importance of settings | For a study, the share of the variation in score between trials that each searched setting accounts for. It holds within the ranges searched. Not the same as feature importance. |
| Internal drift | How far a model's weights, and its activations on a fixed reference set, have moved from a reference snapshot, per layer. |
| Interval | A stretch of execution defined by a count of iterations or epochs, a wall-clock duration, or a stopping condition. |
| Intervention | Overwriting a value in a paused run, such as an activation or a weight. |
| Iteration | One training step: one batch through forward, loss, backward and optimiser update. For classic models, the algorithm's own unit, such as one boosting round. |
| Job | A request to execute a build on a compute target. A job produces a run. |
| Judge model | A language model used as a grader, against a written rubric. Its agreement with people is measured before its grades are trusted. |
| Kernel | The runner component that advances runs and pauses them at boundaries. |
| Keychain | The operating system's own encrypted store for credentials. The default secret store in single-machine mode. |
| Leaderboard | Model versions trained for the same task on the same dataset version and the same split, ranked by a chosen measure, with a trivial baseline among them. |
| Leaking feature | A feature that gives away the target: one recorded after the outcome, or the target under another name. |
| Learning curve | Error against the amount of training data, for training and for validation. It shows whether more data would help. |
| Learning-rate finder | A short trial on a branch in which the learning rate is raised step by step, to show the range in which loss falls and the rate at which training breaks. |
| Lineage | The record of how each state on the timeline came from its parent: by running, by branching, by intervention, by surgery or by a tuning trial. |
| List price | A provider's published price before any discount. What a price API returns. |
| Lockstep | Advancing two or more runs together so they pause at matching boundaries. |
| Loss landscape | The loss drawn along a line between two sets of weights, or on a two-dimensional slice around one. A slice is two directions among many. |
| Manifest | A file kept in a repository that lists the models it defines, with each one's spec or entry point, data and pipelines. |
| Markov chain | States, and the probability of moving from each to each. The next state depends only on the current one. Not a chain of models. |
| Markov decision process | A Markov reward process with a choice of action in each state. A finite one, built as a table, is an environment. |
| Markov reward process | A Markov chain with a reward in each state and a discount, so that each state has a value. |
| Mixed precision | Training with most arithmetic in 16 bits and the rest in 32, for speed and memory. About training; storing a finished model in fewer bits is quantisation. |
| Model card | The record of what a model version is, where it came from, how it performs and for whom, what it is for and what it is not for. Drafted by the product; some fields can only be written by a person. |
| Model catalogue | The description of every built-in model in one form: what it suits, its parameters, how it is stepped and what can be seen inside it. Shown when choosing a model and read by the assistant. |
| Model graph | EpochMirror's own description of a model's structure, independent of framework, in which every component has an address. |
| Neural linear bandit | A learner in which a neural network supplies features and a Bayesian linear model per action estimates reward and uncertainty. It chooses among actions and learns from rewards by exact updates. |
| Node provider | A provider that rents compute nodes, usually with GPUs, on demand through an API and can add nodes as jobs need them. Treated like a cloud provider. |
| Noise | How much a measure moves by chance when nothing has changed. Estimated for every key measure and shown with it. |
| Observation | What an agent is given about the environment at a timestep. It may be less than the environment's full state. |
| Observe mode | A health rule being evaluated and recorded without raising alerts or taking action. |
| Online learning layer | A small trainable layer attached to a trained model. It updates from feedback while the model is in use; the model underneath stays fixed. It comes in kinds: gradient correction and neural linear bandit are built in. |
| Outcome | What actually happened for a prediction, arriving later: whether the customer did churn. Needed for performance drift. |
| Parking | Snapshotting a paused run and releasing its compute, so it costs nothing while idle. Resuming restores it. |
| Passkey | A sign-in key held by a device or a hardware key, confirmed by fingerprint, face or touch. One kind of second step. |
| Phase | One part of an iteration: forward, loss, backward, or optimiser update. In the roadmap, "phase" means a stage of delivery. |
| Pipeline | A sequence of stages that builds, trains, checks and promotes a model automatically. |
| Plan mode | The assistant's mode in which it reads and writes a plan but proposes no actions. |
| Policy | An agent's rule for choosing an action from an observation. Deterministic or stochastic. |
| Population stability index | A standard score for how far a distribution has moved. Below 0.1 is read as low drift, 0.1 to 0.25 as moderate, above 0.25 as high. |
| Prediction record | The stored input, output and model version for one prediction, and its outcome when known. |
| Price list | What each service charges, per unit: fetched from the provider's API where one is published and entered by hand otherwise, each price with its source and dates. |
| Probe | A reader attached to an address that captures a value when the run passes it. A concept probe is a different thing. |
| Profile (of a run) | The time of an iteration divided into its parts, and memory by layer, with a reading of the bottleneck. Not a dataset profile or a detail profile. |
| Promotion | Moving a stage label, such as "production", to a model version. |
| Prompt version | A versioned prompt: a template with named variables, system text, examples, generation options and the model it is for. |
| Proposed action | Something the assistant wants to do, shown on a card with its values and cost, and run only when approved. |
| Pruning | Removing parts of a trained model: single weights (unstructured), or whole units, channels, attention heads or layers (structured). Structured pruning is a kind of surgery. |
| Push back | Returning a run to an earlier state (rewind). Across models, also moving state or gradients from one model to another. |
| Quantisation | Storing a model's numbers in fewer bits, for example 8 in place of 32. |
| Receptive field | The patch of the original input that one position in a convolutional layer's output can see. |
| Recovery code | One of a set of single-use codes given when a second step is set up, for signing in when it is lost. |
| Registry | The server's record of projects, models, versions, datasets, runs, snapshots, lineage and pipelines. |
| Regularisation | A penalty that holds a model back from fitting its training data too closely. A stronger penalty makes a model simpler. |
| Regularisation path | A model's coefficients drawn against regularisation strength. |
| Relevance score | A number from 0 to 1 for how well a passage of documentation answers a question. Only passages above a set score are brought in. |
| Replay | Re-executing from a snapshot to reach a later state. Not a replay buffer. |
| Replay buffer | Past experience an agent keeps and draws from to learn. Not replay of a run. |
| Repository | A source repository connected to a project, from which the product finds models. Each user chooses which appear on their home screen. |
| Reranking | A second step of retrieval in which another model reorders the passages first found. |
| Resampling | A remedy for a rare class that trains on fewer of the common class or more of the rare one. Applied to training rows only, inside each fold. |
| Residual stream | The channel that runs through a transformer's whole stack, holding one vector per token position. Each block reads from it and adds to it. |
| Retrieval set-up | A versioned description of how passages are found for a prompt: the document collection, the chunks, the embedding model, the kind of search, how many passages come back, and any reranking. |
| Return | The sum of the rewards from a timestep to the end of the episode, each discounted by how far ahead it is. |
| Reward | The signal a bandit layer, the tuner or an agent in the gym learns from: a number saying how good an outcome was. |
| Rewind | Restoring a run to a snapshot. |
| Router | The agent that reads each question and hands it to one specialist agent. It has no tools. |
| Run | One model, chain, online learning layer, or agent with its environment, executing one job. The unit that the kernel controls. |
| Runner | The backend process that sits next to a model and executes it. The server starts one per job on the chosen compute target. |
| Safety check | A suite of cases with graders, run against a model version and compared with the same suite on its parent. A result states the cases passed and is never a statement that the model is safe. |
| Saved set of cases | A named, filtered list of cases from the error browser, followed from one model version to the next. |
| Schedule (learning rate) | How the learning rate changes over a run: constant, warm-up, step, cosine, one cycle, or lowered when validation error stops improving. Drawn before the run starts. |
| Search that learns | A search in which each new trial's settings are chosen from a model of the results of earlier trials. Often called Bayesian optimisation. |
| Second step | What a user provides after their password or Google sign-in to prove it is them: an authenticator-app code, or a passkey or security key. Also called MFA. |
| Secret kind | What a secret is for, which fixes its fields, its test and the least permission it needs: cloud and compute, model and artifact storage, data source, hosted model, API, monitoring and alert, price and billing access, general. |
| Secret store | Where secrets are kept: the keychain, an encrypted store held by the server, or an external secret manager. |
| Seed group | The same run started over several seeds and treated as one, with results shown as a middle value and its spread. |
| Segment | A part of the data defined by the values of one or two columns, for which a measure is shown separately. |
| Sensitivity (compression) | The quality a model loses when one layer or block alone is compressed. Measured before choosing what to compress. |
| Server | The long-lived backend process that coordinates and keeps records. |
| Service (billing) | The outside thing that charges for usage: a cloud provider, a node provider, object storage, a hosted model provider. Also the team's own hardware, and any service the team names for a fixed cost. |
| Session | A user's live connection to a run, through the server. Not a sign-in session, which is a separate entry. |
| Session (sign-in) | One sign-in on one browser, with an idle time and a longest life. Not a run. |
| Shadow mode | A bandit layer deciding and learning without its choice being used. |
| Single-machine mode | The server, a local runner and the frontend on one machine, with no sign-in and no cloud account. |
| Smallest change that matters | For a model's key measure, the size of drop worth acting on. A judgement, set per model, with a default by kind of measure. |
| Snapshot | A stored copy of a run's full state: weights, optimiser state, random number generator state, data position and counters. |
| Split | The division of a dataset into training, validation and test sets, or into folds, made by a recorded method. It has a name and a version, and is checked when made. |
| Stage | One model in a chain. In a pipeline, one step of the pipeline. |
| Steering | Adding a direction to a layer's activations, with a chosen strength, while a model predicts. A recorded intervention; every output made under it is marked. |
| Step unit | The granularity of one step: layer, block, token, timestep, phase, iteration, interval, epoch, stage, update, decision, trial, transition, episode or sweep. |
| Stochastic | Involving a random draw. Said of an environment whose next state or reward is drawn from a distribution, and of a policy that samples its action. |
| Stopped early | The status of a trial that a study stopped at a comparison point because others were ahead. Not a failure: the trial keeps its snapshot and can be resumed. |
| Stratified split | A split in which each set keeps the same balance of the target, or of a chosen column. |
| Student and teacher | In distillation, the smaller model being trained and the larger model whose outputs it learns from. |
| Study | A set of related runs treated together: the trials of a tuning study or search, or the folds of a cross-validation. |
| Surgery | A structural change to a model: replacing its head, or inserting, removing, replacing, resizing or freezing parts of it. |
| Sweep | In the gym, one pass of an exact method over every state. Elsewhere, a study that tries a range of values of one setting, as in the tuning view or a prompt sweep. |
| Table-built environment | A finite environment entered in the product as states, actions, probabilities and rewards, with no code. |
| Tabular method | A method that keeps one value for each state, or each state and action, in a table. |
| Tap | The point where an online learning layer reads features: a layer, and a rule for reducing token positions to one vector. |
| Terminated and truncated | Two ways an episode stops: the environment ended it, or a time limit cut it short. The gym shows them as different things, because an agent must learn from them differently. |
| Test set | The rows held back for one honest estimate at the end. Never used for tuning; each use is recorded. |
| Threshold | The value above which a classifier's score becomes a positive decision. Saved with the model version. |
| Time-ordered split | A split in which the latest rows are held out, so a model is tested on what came after its training. |
| Timeline | The stored history of a run and its branches, made of snapshots and lineage records. |
| Timestep | One position in a sequence as a model processes it; for generation this is one token. In the gym, one exchange between an agent and its environment: observe, act, receive. The two are different axes. |
| Tool (assistant) | One operation of the published API, described to a model so that it can ask for it to be used. |
| Tool (billing) | The part of the product that caused a spend: training runs, studies, pipelines, predictions, online layers, the assistant, storage. Not an assistant tool. |
| Training set | The rows a model is fitted on. |
| Transition | One move: in a Markov chain, from one state to the next; in the gym, an observation, the action taken, the reward and the next observation. |
| Trial | One attempt in a tuning study: a branch in which one adjustment is tried and scored. |
| Tuner | The server component that runs tuning studies using reinforcement learning. |
| Tuning study | A search for settings that make a failing or underperforming run work, made of trials within a budget. |
| Tuning view | Training error and validation error against one parameter of a model, with the axis running from simpler to more flexible. Opened from any machine learning model. |
| Unbeaten model | On a view of quality against a second measure, a model that no other is both better and cheaper than. The set of them is often called the Pareto front. |
| Unpriced | Usage of a service that has no price in the price list. Shown with its quantity, never as zero. |
| Unrolled | A recurrent network drawn once per timestep, left to right, so the state can be followed through time. |
| Unused capacity | The part of a fixed cost for hardware that no job used in a period. Shared out among jobs or shown as its own line, as the team chooses. |
| Update | One change to an online learning layer, from one example or small batch of feedback. |
| Update size | For one layer, the size of one iteration's change to its weights divided by the size of the weights. Comparable across layers and models. |
| Validation set | The rows used to choose between settings and between models. Not trained on. |
| Value | What an agent expects the return to be from a state, or from a state and an action. |
| Variance | Error from a model flexible enough to fit the accidents of its training data: its predictions would change a good deal with a different training set. Training error is low and validation error much higher. Not the covariance between features. |
| Verify again | Being asked for the second step before a sensitive action, when the last verification is older than a set time. |
| Warm-up | The period at the start of a run during which a health rule does not apply. A learning-rate schedule that rises at the start is also called a warm-up schedule; the two are unrelated. |
| Watch | A probe that records its value at every step without pausing the run. |
| What-if | For one row, changing feature values and seeing the prediction and its explanation change, with the original beside it. |
| Wrapper | A change applied around an environment, such as a time limit or scaled rewards. Part of the environment's version. |
