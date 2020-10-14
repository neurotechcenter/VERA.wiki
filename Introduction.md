# VERA
**V**ersatile **E**lectrode Localization f**RA**mework was built to simplify electrode localization in ECoG and sEEG. As more and more invasive electrophysiological techniques become available, so do algorithms to make localization as accurate and seamless as possible. Unfortunately, a lot of these methods come with their own tool, making it difficult to compare approaches or unify data structures.

VERA was specifically built to solve this problem. The framework allows other tools to be integrated into existing pipelines without changing the localization pipeline.

# Approach
VERA projects revolve around [Pipeline definition files (.pwf files)] (https://github.com/neurotechcenter/VERA/wiki/Understanding-the-Pipeline-Definition-File). These files define the sequence of operations. The pipeline specifies which [Components](https://github.com/neurotechcenter/VERA/wiki/Components) will be executed and in what order. Additionally, VERA will verify that each Component is supplied with the correct data in the correct Data format. 

VERA will create a Dependency Graph for each Pipeline, which allows the user to dynamically execute a Component, depending on the available data.

# Dependencies
VERA itself is able to run without any external dependencies. Some Components may rely on external software such as SPM12 or FreeSurfer. For this purpose, Components can inform VERA that they require access to the path of some external scripts. These external Dependency requests will show up in the Settings menu and have to be resolved by the user. This way, Resources and Dependency Paths can be shared between Components.
 

