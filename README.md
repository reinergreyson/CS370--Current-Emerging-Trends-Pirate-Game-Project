# CS370--Current-Emerging-Trends-Pirate-Game-Project
Deep Q-Seek Learning
## CS 370 – Pirate Intelligent Agent

### Project Overview

For this project, I developed a pirate intelligent agent using reinforcement learning and neural networks. The objective was to train an agent to navigate an eight-by-eight maze, avoid invalid movements, and consistently reach a treasure located at the destination. The project used deep Q-learning, allowing the agent to learn through experience by receiving rewards and penalties for its actions.

### Work Completed

The starter project provided the `TreasureMaze.py` and `GameExperience.py` classes, the maze environment, helper functions, and the foundation for building and training a neural network. It also included the `build_model()` function, the `train_step()` function, and a partially completed `qtrain()` function.

I completed the deep Q-learning implementation inside `qtrain()`. My code handled selecting random starting positions, observing the environment, choosing between exploration and exploitation, selecting valid actions, recording experiences, training the neural network, tracking win rates, and synchronizing the target network.

During testing, I identified an inconsistency between the training and evaluation processes. The training algorithm restricted the agent to valid movements, but the original `play_game()` function did not. I modified the evaluation function to select only valid actions. I then retrained the model and verified that it successfully reached the treasure from every valid starting position, with zero failed starting positions.

### What Do Computer Scientists Do and Why Does It Matter?

Computer scientists study problems and develop computational solutions using programming, algorithms, data structures, and emerging technologies. Their work matters because software and intelligent systems help organizations improve processes, solve complex problems, automate tasks, and make informed decisions. This project demonstrated how computer science concepts can be used to develop an intelligent agent that learns from experience rather than relying entirely on predefined instructions.

### How Do I Approach a Problem as a Computer Scientist?

I approach problems by breaking them into smaller components, understanding how those components interact, and testing each part systematically. I focus on identifying the underlying cause of a problem rather than simply addressing its symptoms. During this project, I learned that a high training success rate does not necessarily mean an intelligent system is functioning correctly. Independent testing was necessary to identify an inconsistency in the agent's decision-making process. This reinforced the importance of validation, troubleshooting, and continuous improvement.

### What Are My Ethical Responsibilities to the End User and the Organization?

My responsibilities include developing reliable systems, protecting information, identifying potential risks, and being transparent about the limitations of technology. When developing AI systems, I must consider whether the system produces consistent and fair results and whether users can understand and appropriately rely on its decisions. I also have a responsibility to test systems thoroughly before deployment and ensure that automation supports human decision-making rather than creating unnecessary risks or removing appropriate human oversight.

### Technologies and Concepts

- Python
- TensorFlow and Keras
- Neural Networks
- Deep Q-Learning
- Reinforcement Learning
- Experience Replay
- Exploration and Exploitation
- Model Training and Validation
- Algorithmic Troubleshooting

### Project Outcome

The completed intelligent agent achieved a 100% completion result during training and passed independent validation from all tested valid starting positions. This project strengthened my understanding of machine learning, neural networks, algorithm development, and systematic software testing.
