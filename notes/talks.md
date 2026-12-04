Speaker
	Title
	Abstract
	Bio
	Length
	Panel Discussion

Guoquan (Paul) Huang
	Embodied Perception: From Kinematics to Dynamics
	The rapid ascent of embodied AI is fundamentally transforming the landscapes of robotics and extended reality (XR). As cameras and IMUs become ubiquitous, visual-inertial systems—which mirror human visual-vestibular sensory integration—have become critical for spatial perception. However, despite decades of progress, spatial perception such as Visual-Inertial Navigation Systems (VINS) and SLAM still faces significant hurdles that limit their performance in open real-world scenarios, particularly under stringent resource constraints. This talk highlights some of recent research from my lab which aims at pushing these boundaries. We explore expanding system capabilities beyond 6DOF motion estimation to encompass comprehensive 3D perception including both proprioception and exteroception, which integrates motion, depth, geometry, semantics, and force, thus extending from visible scene to invisible force, from kinematics to dynamics.
	Guoquan (Paul) Huang is a Full Professor of Mechanical Engineering (ME) and Computer and Information Sciences (CIS) at the University of Delaware (UD), where he is also the Director of Center for Autonomous and Robotic Systems (CARS) and Robot Perception and Navigation Group (RPNG). He holds the Chief Scientist at Meituan and Board Member of Motorsport Games. He was a Postdoctoral Associate (2012-2014) at MIT CSAIL (Marine Robotics) after receiving his PhD and MS in Computer Science from the University of Minnesota. From 2003 to 2005, and was a Research Assistant (Electrical Engineering) at the Hong Kong Polytechnic University. His research interests focus on state estimation and spatial computing for robotics and XR, including optimal sensing, calibration, localization, mapping, perception, and navigation of autonomous robots and wearable devices. He currently serves as the Senior Editor of IEEE Transactions on Robotics (T-RO), and has organized multiple international workshops and conferences in the fields of robotics, mobility, and physical intelligence. He has received many honors and awards including the ICRA 2022 Best Paper Award (Navigation), 2022 GNC Journal Best Paper Award, and the Finalists of the ICRA 2024 Best Paper Award (Robot Vision), RSS 2023 Best Student Paper Award, ICRA 2021 Best Paper Award (Robot Vision), RSS 2009 Best Paper Award, and Mid-Career Faculty Excellence in Scholarship Award, as well as many faculty research awards from industry such as Google XR and Meta Reality Labs, and from federal agencies such as the NSF and NASA Research Initiation Awards.
	
	OK

Marco Pavone
	Ensuring Physical AI Safety in AI-enabled Autonomous Systems
	In this talk, I will share my perspective on developing safety guardrails to enable the safe deployment of foundation model–driven Physical AI systems. I will highlight key, cross-cutting technologies underpinning this effort, including safety simulation, safety reasoning, and safety data science. The discussion will be grounded in autonomous vehicle (AV) systems, while emphasizing how many of the concepts and results extend more broadly to Physical AI systems.
	Dr. Marco Pavone is a Professor of Aeronautics and Astronautics at Stanford University, where he directs the Autonomous Systems Laboratory. He also leads autonomous systems and physical AI research at NVIDIA. He earned his Ph.D. in Aeronautics and Astronautics from the Massachusetts Institute of Technology in 2010. His research focuses on Physical AI—the development of AI systems grounded in physics, perception, and control that can operate robustly in the real world. His work spans a range of applications, including autonomous vehicles, aerospace systems, and general-purpose robotics.
	
	

Takahiro Ito 
	2. Who Is Responsible for Humanoid Safety: The AI Model, the Controller, or the Safety Supervisor?Central question: Should safety be learned as part of the robot’s intelligence, enforced through independent safety mechanisms, or achieved through both?

Possible discussion questions:


Can general-purpose robot foundation models learn reliable safety constraints, or will independent safety supervisors always be necessary?
How can high-level AI decisions be reconciled with hard physical constraints?
What happens when a safety filter rejects an action essential for completing the task?
Can runtime monitoring and control provide meaningful guarantees when the underlying AI policy is a black box?Why it fits: This is probably the most technically provocative topic. Kuan Fang could bring the robot-learning perspective, Marco Pavone the planning and Physical AI safety perspective, Yan Gu the control and locomotion perspective, and Paul Huang the sensing and state-estimation perspective.Basket Ball Robot (CUE) Safety Design
	Toyota’s basketball robot series, CUE, has been developed as a platform for exploring AI, robotics, and autonomous motion technologies through basketball shooting and on-court mobility. The latest platform, CUE7, is a large-scale humanoid basketball robot designed to move across a full-sized basketball court and perform shooting demonstrations in front of live audiences. While such performances require advanced mobility and motion-generation capabilities, operating a large humanoid robot in a public environment also demands robust safety and reliability measures.
In this invited talk, we introduce the safety design of CUE7, developed based on lessons learned from previous generations of the CUE platform. To improve hardware reliability, we redesigned key system components, including internalized cable routing, simplified power-distribution architecture, and a ring-based communication topology. These improvements aim to reduce failure risks associated with wiring, power supply, and communication systems during operation.
Recognizing that it is not possible to prevent every abnormal event in advance, we also developed a Safe Stop function to mitigate risks when anomalies occur. When an abnormal condition is detected either manually or by system monitoring, the controller switches from the nominal reinforcement-learning-based motion controller to a model-based controller focused on maintaining a stable posture and safely stopping in place. The system monitors multiple layers of robot operation, including motion trajectories, self-collision conditions, device status, control processes, and policy outputs.
We present the design concept and evaluation of the Safe Stop function, including error-injection tests, and discuss practical considerations for reliability and fail-safe design of humanoid robots operating in entertainment venues and other public environments.
	
	
	

Kuan Fang
	Scaling Humanoid Dexterity with Generative and Physical Priors
	Humanoid robots promise to bring general-purpose dexterity into environments built for people, yet the data needed to learn such dexterity remains costly to collect through teleoperation and motion capture. Generative models offer rich priors over how humans and objects interact, but their outputs are rarely consistent with the embodiment, geometry, and contact constraints of a real robot. In this talk, I will present two recent works that integrate generative priors with physical priors to synthesize robot data at scale from minimal human input. First, I will introduce KinoGen, which conditions a pretrained video generator on simulator renderings of the robot and the object and reconstructs the generated videos into reference motions for humanoid loco-manipulation in the robot configuration space. Second, I will introduce CorDex, which expands a single human demonstration into diverse functional grasp data for dexterous hands through object generation, correspondence-based grasp transfer, and optimization-based adaptation. I will conclude with the lessons shared across these works and the open challenges toward learning whole-body and hand-level dexterity at scale.
	 Kuan Fang is an Assistant Professor of Computer Science at Cornell University. His research draws on robotics, machine learning, and computer vision to enable robots that acquire, transfer, and continually improve their skills in the open world. Before joining Cornell, he was a postdoctoral researcher at UC Berkeley and a researcher at the Boston Dynamics AI Institute. He received his Ph.D. and M.S. from Stanford University and his bachelor's degree from Tsinghua University. His research has been recognized with the Best Paper Awards of IEEE RA-L and ICRA, and a Computing Innovation Fellowship.
	30min
	OK

Yan Gu
	Physics as Evidence: Assuring Humanoid Safety When the World Moves
	 Humanoid robots are beginning to work in places that rarely hold still, such as ship decks, moving buses, and spaces shared with people who push them, bump into them, and hand objects to them. In these settings, strong performance in the lab says little about whether a robot will stay upright, recover from a disturbance, or fall safely. This talk argues that physics should play two roles in humanoid safety. It should shape the safeguards, and it should supply the evidence that those safeguards work. I will first present our work on humanoids operating in non-inertial environments, where physics-based models of how the environment moves allow humanoids to keep their balance on moving platforms, with validation in shipboard field tests. I will then discuss why robots driven by foundation models need modular safety guardrails that monitor and intervene separately from the learned policy. I will also argue that for humanoids, these guardrails should rest on physical quantities such as stability margins. I will close with open questions about what evidence is enough to trust a humanoid running a learned policy around people, and why that evidence must be measured on hardware rather than assumed from simulation.
	 Dr. Yan Gu received her B.S. degree in Mechanical Engineering from Zhejiang University in 2011 and her Ph.D. degree in Mechanical Engineering from Purdue University in 2017. She was with the Department of Mechanical Engineering at the University of Massachusetts Lowell (UML) as an Assistant Professor between 2017 and 2022. She joined the School of Mechanical Engineering at Purdue University as an Associate Professor in 2022. Her long-term research goal is to realize autonomous and intelligent humanoid locomotion and manipulation in dynamic, complex open-world environments.
She received the Young Investigator Program (YIP) Award from the Office of Naval Research in 2024, Faculty Early Career Development Program (CAREER) Award from the National Science Foundation in 2021, Verizon’s 5G Robotics Challenge Award in 2019, Excellence in Teaching Award from UML's College of Engineering in 2019, Magoon Teaching Award from Purdue's College of Engineering in 2013, Frederick N. Andrews Fellowship at Purdue University in 2011, and Chu Kochen Scholarship at Zhejiang University in 2010.
Dr. Gu is an Associate Editor for IEEE/ASME Transactions on Mechatronics, IEEE Robotics and Automation Letters, and IFAC Mechatronics, as well as a Guest Editor for the Special Issue “Impact-Aware Robotics” of IEEE Transactions on Robotics.
	
	OK

Yafei Hu
	Reconstructing the World for Robotic Manipulation: From Geometry, Appearance to Physics
	Building simulatable worlds from real-world sensory data for robotic manipulation is vital for robots to reason about physical interactions and potentially enables test-time training. Most previous approaches focus on geometric asset generation and relatively simple manipulation tasks. In this talk, I will introduce my recent research on reconstructing high-fidelity appearance, geometric priors, and physical parameters to build simulatable environments that serve as explicit world models, for simulating physical interactions and supporting physics-aware manipulation tasks.
	
	
	OK

