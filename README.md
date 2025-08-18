# Cross-Architectural-Benchmarking
To scientifically decide which is the most promising architecture for generalized intelligence(AGI).

## A. Architectures:
We're comparing the ability to generalize, parametric & learning efficiency performance, and forgetting 4 different SoTA architectures accross an exhaustive set of parameters.
1. Continuous Thought Machines(CTMs)
2. Diffusion based: Diffusion Transformers(DiT)
3. World Model based: DreamerV3
4. Simple Transformer Based: OpenVLA

The reason we're calling it exhaustive benchmarking is that we'll have three different sized variations for each of models for each of the architectures. All variations will be similar  in configuration shapes, meaning they'll have **proprtional parameters** distribution across different parts.


Here's the environments that we're planning on executing the training:

## B. Environments:
### Single Player:
1. Bring Ball - [Deep Mind Control Suite](https://github.com/google-deepmind/dm_control/blob/main/dm_control/suite/README.md)
2. Swimmer 6 Links - [Deep Mind Control Suite](https://github.com/google-deepmind/dm_control/blob/main/dm_control/suite/README.md)
3. QWOP Gym [link](https://github.com/smanolloff/qwop-gym)
4. PybulletDrone - Gymnasium Third Party [link](https://github.com/utiasDSL/gym-pybullet-drones)

### Multi Player(4 will be short listed):
1. DM-Control Soccer
2. **Petting Zoo**
    - Buttefly:
      - Cooperative pong
      - Knights archers zombies
    - 3rd Party:
      - Partially Observable Grid Environment for Multi Agents(POGEMA)
      - Drone Swarm Search Env(DSSE)
    - SISL:
      - Waterworld [link](https://pettingzoo.farama.org/environments/sisl/waterworld/)
3. Classic:
    - Chess or Go
    - Atari(Ice Hockey, Combat Plane)
4. Quadrapong/basketball pong


## C. Challenges:
### Hyperparameter Induced Biasness/Unfairness:
1. For the different sized variations of the models.


## D. Design Decisions:
### Generalized Input Block
### Generalized Output Layer

## E. Training & Benchmarking Sequence:
### 1. One, Single Player Env Benchmarking:

