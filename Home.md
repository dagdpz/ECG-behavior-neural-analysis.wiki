Welcome to the ECG-behavior-neural-analysis wiki!

# ECG related behavior and neural analysis
***

Software Requirements:

* MATLAB - 2014b or later
* If you are planning to do ECG related neural analysis, following packages are required
    * Download [Fieldtrip toolbox](http://www.fieldtriptoolbox.org/) and add it to path. Please be aware that you should not add FieldTrip with all subdirectories to your path. Therefore, do 

            addpath(<path_to_fieldtrip>)

            ft_defaults
 
            [ftver, ftpath] = ft_version;
            rmpath(fullfile(ftpath, 'external', 'signal'))
            rmpath(fullfile(ftpath, 'external', 'stats'))
            rmpath(fullfile(ftpath, 'external', 'images'))

      `<path_to_fieldtrip>` is the absolute path to the folder to which Fieldtrip toolbox was downloaded

    * Download LFP analysis pipeline from [here](https://github.com/dagdpz/LFP_timefrequency_analysis), and add it to the path using 

            addpath(<path_to_lfp-analysis-pipeline>)

      `<path_to_lfp-analysis-pipeline>` is the absolute path to the folder to which LFP analysis pipeline was downloaded

    * Alternatively, you can download Fieldtrip toolbox and lfp analysis pipeline and add the above lines of code to your MATLAB startup file

Rest of this document walks through the procedure for running the ECG related behavior and neural analysis pipeline. Three steps are required for running the ECG-behavior-neural-analysis pipeline:

1. Make sure the software requirements are met. 
2. Create one or more settings file as a matlab script (.m file) as described below. 
3. Run the [ecg_bna_analysis.m](https://github.com/dagdpz/ECG-behavior-neural-analysis/blob/master/ecg_bna_analysis_main.m) by setting the variable `settings_filepaths` as a cell of strings containing the absolute path to the created setting files. 

Example: 

    settings_filepaths = ...
        {'C:\Users\snair\Documents\GitHub\ECG-behavior-neural-analysis\settings\Curius\ecg_bna_settings_Curius_inactivation.m', ...
        'C:\Users\snair\Documents\GitHub\ECG-behavior-neural-analysis\settings\Curius\ecg_bna_settings_Curius_baseline1.m', ...
        'C:\Users\snair\Documents\GitHub\ECG-behavior-neural-analysis\settings\Cornelius\ecg_bna_settings_Cornelius_inactivation_ecg_by_block.m', ...
        'C:\Users\snair\Documents\GitHub\ECG-behavior-neural-analysis\settings\Cornelius\ecg_bna_settings_Cornelius_baseline_ecg_by_block.m'};

## Creating a settings file

This section explains the settings to be configured for running the ECG related behavior and neural analysis. All settings which can be configured are saved inside a structure called `ecg_bna_cfg` which is set by the function **ecg_bna_define_settings.m**. 

### Settings for data folders and analysis

***

**ecg_bna_cfg.results_folder** - absolute path to the folder where the results of analysis should be stored. 

Example:
        
        ecg_bna_cfg.results_folder = 'Y:\Personal\Sarath\Results\ECG_BNA_Results';

***

**`ecg_bna_cfg.version`** - a version to be defined for the analysis. This can be a user defined string to indicate the version of the analysis. The analysis results will be stored in different folders for different versions. Therefore, if same settings has to be applied for two analyses, a different value can be set as `ecg_bna_cfg.version`. 

Example: 
        
        ecg_bna_cfg.version = 'Magnus_dPul_ECG_LFP';

The results of the analyses will be stored under a sub folder `[ecg_bna_cfg.results_folder/ecg_bna_cfg.version]`. For example, if 
`ecg_bna_cfg.results_folder = 'Y:\Personal\Sarath\Results\ECG_BNA_Results'` and 
`ecg_bna_cfg.version = 'Magnus_dPul_ECG_LFP'` then results will be stored under `'Y:\Personal\Sarath\Results\ECG_BNA_Results\Magnus_dPul_ECG_LFP'`

***

**`ecg_bna_cfg.info_filepath`** - absolute path to the sorted neurons excel file, from which information about sessions and individual sites can be obtained (for future use, ignore now)

Example: 
        
        ecg_bna_cfg.info_filepath = 'Y:\Projects\PPC_pulv_body_signals\ephys\MIP_inactivation_20190314\Mag_sorted_neurons.xls';

***

**`ecg_bna_cfg.use_datasets`** - dataset to be used for analysis, see entry **Set** in the sorted neurons excel file
 only those sessions belonging to **Set** = `ecg_bna_cfg.use_datasets` will be used for analysis (for future use, ignore now)

Example:
        
        ecg_bna_cfg.use_datasets = [31];

***

**`ecg_bna_cfg.session_info`** - info about sessions to be analysed
should be a 1 x N struct, N = number of sessions to analyse. Each struct element the struct should contain the following fields:

* Monkey:             name of monkey (string)
* Date:               recording date (string of format YYYYMMDD)
* Input_LFP:          absolute path to the file(s) containing LFP data for the session (This file should be the one created by the pre-processing pipeline whose name is sites_XXX.mat where XXX is the session name). If more than one file is specified, it should be written as a cell array. 
* Input_ECG:          absolute path to the file containing the Rpeak information for the session
* Input_ECG_preproc:  absolute path to the file containing the raw ECG data for the session (This file should be created by the pre-processing pipeline and the name usually is by_block_XXX.mat where XXX is the session name). 
* Input_ECG_combined: absolute path to the folder containing the combined ECG data for all blocks of a session (This folder contains files which store the unprocessed raw ECG data, name usually is ?). 
* Preinj_blocks:      Blocks to be considered for pre-injection, should be integer or array of integers
* Postinj_blocks:     Blocks to be considered for post-injection, should be integer or array of integers
   * integer - only one block (whose block number is specified by the given integer) is considered for post-injection
   * integer array - all blocks from integer array are considered as post-injection

The field `Input_ECG_preproc` is required only if pre-processed ECG data is not available. The fields `Preinj_blocks` and `Postinj_blocks` can be left empty if the file specified in `Input_ECG` (i.e., the file containing Rpeak information) already specifies the first block after injection. 

Example:

        ecg_bna_cfg.session_info(1) = ...
            struct('Monkey',        'Magnus', ...
               'Date',          '20190131', ...
               'Input_LFP',         
    {{'Y:\Projects\PPC_pulv_body_signals\ephys\dPul_control_20190131\sites_Magnus_20190131.mat', ...
    'Y:\Projects\PPC_pulv_body_signals\ephys\dPul_control_20190131_rest\sites_Magnus_20190131.mat'}}, ...
               'Input_ECG',         'Y:\Projects\PhysiologicalRecording\Data\Magnus\20190131\20190131_ecg.mat', ...
               'Input_ECG_preproc', 'Y:\Projects\PhysiologicalRecording\ephys\ECG_reaching\by_block_Magnus_20190131.mat', ...
               'Preinj_blocks',  [1 3], ...
               'Postinj_blocks', []);  
            
        % To add a new session to analyse, increment the counter by 1 and add a new
        % value into the ecg_bna_cfg.session_info struct
        % Example: 
        % ecg_bna_cfg.session_info(2) = ...
        %     struct('Monkey',        'Magnus', ...
        %            'Date',          '20190213', ...
        %            'Input_LFP',         'Y:\Projects\PPC_pulv_body_signals\ephys\MIP_inactivation_20190213\sites_Magnus_20190213.mat', ...
        %            'Input_ECG',         'Y:\Projects\PhysiologicalRecording\Data\Magnus\20190213\20190213_ecg.mat', ...
        %            'Input_ECG_preproc', 'Y:\Projects\PhysiologicalRecording\ephys\ECG_reaching\by_block_Magnus_20190213.mat', ...
        %            'Preinj_blocks',  [1 3 5], ...
        %            'Postinj_blocks', []);

***

**`ecg_bna_cfg.analyses`** - what kind of analyses should be performed on LFP data
This field should be a cell array of strings. Currently supported analyses are 

* Rpeak_evoked_ECG       - Averaged ECG waveform centered around Rpeak
* Rpeak_evoked_onset     - Probability of onset of an event w.r.t Rpeak phase and absolute time from Rpeak
* Event_trig_R2Rt        - Variability in ECG Rpeak-to-Rpeak interval relative to an event onset
* Rpeak_evoked_LFP       - LFP evoked by an ECG Rpeak
* Rpeak_evoked_TFS       - Averaged LFP time freq spectrogram in a window around the Rpeak occurence
    
Example:

       ecg_bna_cfg.analyses = {'Rpeak_evoked_ECG', 'Rpeak_evoked_onset', 'Event_trig_R2Rt', ...
           'Rpeak_evoked_LFP', 'Rpeak_evoked_TFS'};

***

## Settings common for neural and behavior analysis

***

**`ecg_bna_cfg.random_seed`** - random seed for random number generator for reproducibility (for future use, ignore now)

 Example:

        ecg_bna_cfg.random_seed = rng; %random number generator used to set random seed

***

**`ecg_bna_cfg.plottrials`** - whether to plot ECG data for individual trials. Set to true for plotting raw ECG, ECG b2bt and ECG Rpeaks for individual trials of all sessions being analysed, false otherwise. 

 Example:

        ecg_bna_cfg.plottrials = false;

***

**`ecg_bna_cfg.analyse_states`** - define the time windows around the Rpeak for calculating the LFP time frequency spectrograms and evoked LFP response. 

  This field must be a 1x4 cell array. Each column represents the following elements

  * An identifier of event (here Rpeak onset) around whose onset the window is referenced. Example: 'Rpeak'
  * Name of the reference state (window) - a string representing name of the reference event (Rpeak onset)
  * Start time offset - offset in seconds from Rpeak onset for the start of time window. i.e., start time = 
    Rpeak onset time + Start time offset
  * End time offset - offset in seconds from Rpeak onset for end of time window. i.e., end time = Rpeak onset 
    time + end time offset

  Example usage: 

        ecg_bna_cfg.analyse_states = {'ecg', 'ECG peak', -0.4, 0.4};

***

** ecg_bna_cfg.random_permute_triggers ** - whether to perform a permutation test for evoked LFP and evoked ECG with randomly shuffled triggers. If true, the Rpeak onset times will be randomly shuffled and evoked LFP and evoked ECG will be computed relative to the shifted Rpeak onsets. This will be repeated `ecg_bna_cfg.n_shuffles` times and the average will be plotted. 

Example: 

        ecg_bna_cfg.random_permute_triggers = false;

***

** ecg_bna_cfg.n_shuffles ** - number of times the Rpeak onsets should be shuffled for shifted evoked LFP and shifted evoked ECG computation. 

Example: 

        ecg_bna_cfg.n_shuffles = [];
        if ecg_bna_cfg.random_permute_triggers
            ecg_bna_cfg.n_shuffles = 100;
        end

***

### Settings for trial conditions

Note: By condition, we mean a combination of choice/instruscted, pre/post-injection, type and effector, and hand-space

***

**`ecg_bna_cfg.compare.types`** - trial types to be included in the analysis
 This field should be a vector of integers specifying the types to be analysed. 
 Entries should be same as one of the values available in the 'type' field in the input LFP data
 
Examples (use any one): 
   
       ecg_bna_cfg.compare.types = [4]; % only analyse trials with type = 4
       ecg_bna_cfg.compare.types = [4, 2]; % analyse trials with type = 4 and type = 2 separately
       ecg_bna_cfg.compare.types = inf; % Ignore trial type (trials with any type value are combined)

***

**`ecg_bna_cfg.compare.effectors`** - effectors to be included in the analysis
 This field should be a vector of integers specifying the effectors to be included in analysis. 
 Entries should be same as one of the type specified in the 'effector' field in the input LFP data
 
 Examples (use any one): 
 
        ecg_bna_cfg.compare.effectors = [4]; % analyse only trials with effector = 4 
        ecg_bna_cfg.compare.effectors = [4, 6]; % analyse trials with effector = 4 and effector = 6 separately  
        ecg_bna_cfg.compare.effectors = inf; % Ignore effector (trials with any effector value are combined)

***

** ecg_bna_cfg.compare.success ** - trials are to be included in the analysis based on success

This field should be inf or a vector of integers specifying the success type to be included in analysis. 
Entries should be same as one of the type specified in the 'success' field in the input LFP/ECG data

Examples (use any one):

         ecg_bna_cfg.compare.success = 0; % analyse only successful trials
         ecg_bna_cfg.compare.success = 1; % analyse only unsuccessful trials
         ecg_bna_cfg.compare.success = [0, 1]; % analyse successful and unsuccessful trials separately
         ecg_bna_cfg.compare.success = inf; % ignore success (both successful and unsuccessful trials are combined)

***

**`ecg_bna_cfg.compare.choice_trials`** - which type of choice trials are to be included in the analysis

Examples (use any one):

        ecg_bna_cfg.compare.choice_trials = 0;  % analyse only instructed trials
        ecg_bna_cfg.compare.choice_trials = 1;  %analyse only choice trials
        ecg_bna_cfg.compare.choice_trials = [0, 1]; %analyse choice and instructed trials separately
        ecg_bna_cfg.compare.choice_trials = inf; %ignore choice (both choice and instructed trials are combined)

***

**`ecg_bna_cfg.compare.reach_hands`** - reach hands to be included for analysis. This field can contain only values 'R', 'L' or inf. 

Examples (use any one): 

        ecg_bna_cfg.compare.reach_hands = {'L'}; %include only those trials in which reach hand is left  
        ecg_bna_cfg.compare.reach_hands = {'R'}; %include only those trials in which reach hand is right
        ecg_bna_cfg.compare.reach_hands = {'L', 'R'}; %analyse the trials in which reach hand is left and right separately
        ecg_bna_cfg.compare.reach_hands = inf; %ignore hand label (trial with any hand label is combined)

***

**`ecg_bna_cfg.compare.reach_spaces`** - reach space to be included for analysis. This field should be nan or a cell array that contain only values 'R', 'L' or inf.

 Examples:
 
        ecg_bna_cfg.compare.reach_spaces = {'L'}; %include only those trials in which acquired target is on left  
        ecg_bna_cfg.compare.reach_spaces = {'R'}; %include only those trials in which acquired target is on right  
        ecg_bna_cfg.compare.reach_spaces = {'L', 'R'}; %analyse the trials in which acquired target is on left and on right separately 
        ecg_bna_cfg.compare.reach_spaces = inf; %ignore space label (trial with any acquired target position is combined)

***

**`ecg_bna_cfg.compare.exclude_handspace`** - hand space combinations to be excluded from analysis. This field should be a cell array with each element containing the hand and space label to be excluded. If no hand-space conditions are to be excluded, leave empty

 Examples (use any one):

        ecg_bna_cfg.compare.exclude_handspace = {'LR', 'RL'}; %exclude left hand right space and right hand left space trials
        ecg_bna_cfg.compare.exclude_handspace = {'LL', 'RR'}; %exclude left hand left space and right hand right space trials
        ecg_bna_cfg.compare.exclude_handspace = {'RL', 'RR'}; %exclude right hand left space and right hand right space trials
        ecg_bna_cfg.compare.exclude_handspace = {}; %no hand-space labels excluded from analysis

***

**`ecg_bna_cfg.compare.perturbations`** - perturbations to be included in the analysis. This field should be nan, 0, 1 or [0, 1]

 Examples (use any one):

        ecg_bna_cfg.compare.perturbations = 0; % analyse only pre-injection trials
        ecg_bna_cfg.compare.perturbations = 1; % analyse only post-injection trials
        ecg_bna_cfg.compare.perturbations = [0, 1]; % consider the pre-injection and post-injection trials separately
        ecg_bna_cfg.compare.perturbations = nan; % combine the trials with any perturbation value 

***

**`ecg_bna_cfg.diff_condition`** - differences in conditions to be analysed for LFP time frequency spectrogram and LFP-LFP phase synchronization measures. Currently differences can be calculated between choices, perturbations, and type/effector pairs. 

 This field should be a cell array, with each entry being another cell array. Each entry should specify the condition to 
 be compared and the respective values. For example, `ecg_bna_cfg.diff_condition(1) = {{'perturbation', {0, 1}}};` would 
 compute difference between each of the hand-space conditions of post- and pre-injection trials. 

 Two comparisons can be nested. For example, 
 `ecg_bna_cfg.diff_condition(2) = {{'perturbation', {0, 1}, 'choice', {0, 1}}};` computes the difference between post and 
 pre-injection trials among instructed trials and choice trials separately and then compute a difference between these. 
 i.e., Choice(Post - Pre) - Instructed(Post - Pre). 

 Examples (use any one): 
      
      % Single parameter comparison
      % Compute difference of TFS between all pre- and all post-injection trials
      ecg_bna_cfg.diff_condition(1) = {{'perturbation', {0, 1}}};
      
      % Single parameter comparison
      % Compute difference of TFS between all choice and all instructed trials
      ecg_bna_cfg.diff_condition(1) = {{'choice', {0, 1}}};

      % Single parameter comparison
      % Compute difference of TFS between all trials of two kinds of type-effector
      ecg_bna_cfg.diff_condition(1) = {{'type_eff', {[4 6], [1 0]}}};

      % Multiple comparisons
      % Compute difference of TFS between pre- and post-injection, choice and instructed trials, and two kinds of type-effector
      ecg_bna_cfg.diff_condition(1) = {{'perturbation', {0, 1}}};
      ecg_bna_cfg.diff_condition(2) = {{'choice', {0, 1}}};     
      ecg_bna_cfg.diff_condition(3) = {{'type_eff', {[4 6], [1 0]}}};

      % Muliple and nested comparison
      % Compute difference of TFS between pre- and post-injection, choice and instructed trials
      ecg_bna_cfg.diff_condition(1) = {{'perturbation', {0, 1}}};
      ecg_bna_cfg.diff_condition(2) = {{'choice', {0, 1}}};
      % nested difference of Instructed(Post - Pre) - Choice(Post - Pre) 
      ecg_bna_cfg.diff_condition(3) = {{'perturbation', {0, 1}, 'choice', {0, 1}}};

***

** ecg_bna_cfg.diff_color ** - Colors to be used for plotting the analysis curves for different conditions being compared. Should be a cell array with same number of elements as ecg_bna_cfg.diff_condition. Each element should be an Kx3 array specifying the RGB colors' values for K different conditions compared. 

Example: if `ecg_bna_cfg.diff_condition(1) = {{'type_eff', {[4 6], [1 0]}}};`, then

        ecg_bna_cfg.diff_color = {};
        ecg_bna_cfg.diff_color{1} = [0, 0.5, 0.5; 0, 1, 1];

***

** ecg_bna_cfg.diff_legend ** - legends to be used while plotting the different conditions being compared

Example: if `ecg_bna_cfg.diff_condition(1) = {{'type_eff', {[4 6], [1 0]}}};`, then

        ecg_bna_cfg.diff_legend = {};
        ecg_bna_cfg.diff_legend{1} = {'Task', 'Rest'};

**`ecg_bna_cfg.mintrials_percondition`** - minimum number of trials per condition to be satisfied to consider a site for averaging. If for a site, for any condition, the  number of valid (non-noisy) trials is less than mintrials_percondition, the site is not considered for averaging. Set ecg_bna_cfg.mintrials_percondition = 1 to consider a site if at least one valid trial is obtained (keep minimum value of 1)

 Example:

        ecg_bna_cfg.mintrials_percondition = 5; %consider those sites with atleast 5 trials for each condition

***

### Settings for defining trial start and end

***

**`ecg_bna_cfg.trialinfo.start_state`** - ID of the reference state which indicates start of a trial. 
 
 Example:
 
        ecg_bna_cfg.trialinfo.start_state = lfp_tfa_states.FIX_ACQ; %reference for  trial start is the onset of fixation acquisition

***

**`ecg_bna_cfg.trialinfo.ref_tstart`** - offset to be considered from the onset of trial start reference state for 
 calculating the trial start time. i.e., trial start time = onset of trial start state + start offset
 
 Examples: 

        ecg_bna_cfg.trialinfo.ref_tstart = -0.5; % trial start time = onset time of ecg_bna_cfg.trialinfo.start_state - 0.5
        ecg_bna_cfg.trialinfo.ref_tstart = 0.5; % trial start time = onset time of ecg_bna_cfg.trialinfo.start_state + 0.5

***

**`ecg_bna_cfg.trialinfo.end_state`** - ID of the reference state which indicates start of a trial

 Example:

        ecg_bna_cfg.trialinfo.end_state = lfp_tfa_states.TAR_HOL; %reference state for trial start is the onset of target hold

***

**`ecg_bna_cfg.trialinfo.ref_tend`** - offset to be considered from the onset of trial end reference state for calculating the trial end time. i.e., trial end time = onset of trial end state + end offset
 
 Examples:

        ecg_bna_cfg.trialinfo.ref_tend = 0.5; %trial end time = onset time of ecg_bna_cfg.trialinfo.end_state + 0.5;
        ecg_bna_cfg.trialinfo.ref_tend = -0.5; %trial end time = onset time of ecg_bna_cfg.trialinfo.end_state - 0.5
***

**`ecg_bna_cfg.save_fig_format`** - Format(s) to save the resulting figures. This should be a cell array containing one or multiple formats in which figure should be saved. The valid formats are 'pdf', 'eps', 'svg', 'png', 'tif', 'jpg' and 'bmp' (if no format is given, figures will be saved in 'png' format). 

Examples:

        ecg_bna_cfg.save_fig_format = {'png'}; % save figure as png only
        ecg_bna_cfg.save_fig_format = {'png', 'pdf'}; % save figure as png and pdf

***

## Settings relevant only for behavior analysis

***

** ecg_bna_cfg.event_triggers - define the time windows relative to an event onset to analyse variation of R2Rt triggered by an event onset. This must be a Nx4 cell array, N = number of windows to analyse. Each row corresponds to one time window (around an event onset) and contain following elements
* Identifier of state to which the epoch is referred, see lfp_tfa_global_states, Example:  lfp_tfa_states.CUE_ON
* Name of the window - string (used for labeling purposes in plots) eg: 'FHol'
* Start time offset - offset in seconds from reference state onset for the window start. i.e., Window start time = Reference state onset time + Start time offset
* End time offset - offset in seconds from ref. state onset for window end. i.e., Window end time = Ref. state onset time + end time offset

Example: 

        ecg_bna_cfg.event_triggers = {lfp_tfa_states.REA_INI,   'Reach ini',    -0.5,   0.5;...
                                      lfp_tfa_states.REWARD,    'Rwd',      -0.5,   0.5; ...
                                      lfp_tfa_states.ITI,       'ITI',      -0.5,   0.5};

***

** ecg_bna_cfg.normalize_R2Rt ** - Whether or not to normalize the R2R interval for plotting. Set to true for normalizing, otherwise set to false. If set to true, the R2R interval for each trial is normalized by the mean R2R interval for that trial period, see ecg_bna_cfg.trialinfo for the definition of trial period

Example: 

        ecg_bna_cfg.normalize_R2Rt = true;

***

** ecg_bna_cfg.analyse_Rpeak_states ** - define the time windows relative to the Rpeak onset to compute the probability of an event onset. This must be a Nx4 cell array, N = number of windows to analyse. Each row contains the following elements: 
* Identifier of state (event) whose onset probability is to be computed, see lfp_tfa_global_states, Example:  lfp_tfa_states.REA_INI
* Name of the state (event) - string indicating the name of the event (used for labeling purposes in plots) eg: 'Reach ini'
* Window period - a 1x2 vector representing the start and end time of the window relative to the Rpeak onset during which the event onset probability should be computed. 
* ECG phase - a string indicating the start of an ECG phase. Currently can only be 'afterRpeak' which means ECG phase is considered as the time between an Rpeak preceding the event onset and the next Rpeak. 

Example: 

        ecg_bna_cfg.analyse_Rpeak_states = {lfp_tfa_states.REA_INI,   'Reach ini', [-0.25 0.25], 'afterRpeak'; ...
                                    lfp_tfa_states.REWARD,    'Reward', [-0.25 0.25], 'afterRpeak'; ...
                                    lfp_tfa_states.ITI,       'ITI', [-0.25 0.25], 'afterRpeak'};

***


## Settings relevant only for neural analysis

***

**`ecg_bna_cfg.process_LFP`** - whether to calculate the LFP time frequency spectrograms and noise trial detection. If the time frequency spectrograms for the given sessions were already calculated, it can be reused by setting 'ecg_bna_cfg.proc_lfp_folder' as the folder where the results are stored. In this case, set this variable to false. If this variable is set to false, but the LFP time frequency spectrograms are not available in the specified folder in 'ecg_bna_cfg.proc_lfp_folder', the time frequency spectrograms will be calculated and stored in  ecg_bna_cfg.results_folder.  If the time frequency spectrograms should be computed newly, set this variable to true. 

Examples (use any one):
        
        ecg_bna_cfg.process_LFP = false; %do not compute time frequency spectrograms, noise detection and baseline power calculation
        ecg_bna_cfg.process_LFP = true; %compute time frequency spectrograms, noise detection and baseline power calculation

***

**`ecg_bna_cfg.proc_lfp_folder`** - folder where the results of LFP time frequency spectrograms are stored. This need to be filled in if `ecg_bna_cfg.process_LFP = false`. 

Example: 
        
        ecg_bna_cfg.proc_lfp_folder = [];
        if ~ecg_bna_cfg.process_LFP
            ecg_bna_cfg.proc_lfp_folder = ...
                'Y:\Personal\Sarath\Results\LFP_TFA_Results\Magnus_dPul\Processed LFP';
        end

***

**`ecg_bna_cfg.compare.targets`** - targets to be included in the analysis. This field should be a cell array of strings which indicate the target names. The target names should be same as the target field in the LFP data structure. Those targets which are not in the analysed sessions will be ignored. **This field is required only if ECG related neural analysis (Rpeak_evoked_LFP or Rpeak_evoked_TFS) is performed. **

Example:
  
        ecg_bna_cfg.compare.targets = {'MIP_R', 'MIP_L'}; 

***

**`ecg_bna_cfg.ref_hemisphere`** - reference hemisphere for hand-space labelling. This field can take values 'R' (for right hemisphere) or 'L' (for left hemisphere). `ecg_bna_cfg.ref_hemisphere` is used for labeling contra- and ipsi- hand and space. Set `ecg_bna_cfg.ref_hemisphere` to lesioned hemisphere for ipsilesional and contralesional labeling. Set `ecg_bna_cfg.ref_hemisphere` to recorded hemisphere for ipsi lateral and contra lateral labeling. For example, if right hemisphere is lesioned and `ecg_bna_cfg.ref_hemisphere = 'R'`, right hand and right space are ipsi-lesional and left hand and left space are contra-lesional. **This field is required only if ECG related neural analysis (Rpeak_evoked_LFP or Rpeak_evoked_TFS) is performed. **

Example:

        ecg_bna_cfg.ref_hemisphere = 'R'; 

***

### Settings for grand averaging

**The settings in this section is required only when doing ECG related neural analysis. i.e., ecg_bna_cfg.analyses contains Rpeak_evoked_LFP and/or Rpeak_evoked_TFS**

***

**`ecg_bna_cfg.compute_avg_across`** - how to average data across multiple sessions/sites. This field can take values 'sessions' and/or 'sites'. 

* 'sessions' - average the session averages (a session average is the average of site averages within a session)
* 'sites' - average across sites, regardless of which session they come from. 

 Example usage: 
 
       ecg_bna_cfg.compute_avg_across = {'sessions', 'sites'}; %compute both averages across session averages and across site averages

***

### Settings for statistical test for significance of difference between TFR average across sites

**The settings in this section are required only if ecg_bna_cfg.analyses contains Rpeak_evoked_TFS**

***

**`ecg_bna_cfg.fd_rate`** - Desired false discovery rate for multiple comparison correction for statistical significance tests. See https://de.mathworks.com/matlabcentral/fileexchange/27418-fdr_bh?focused=5807896&tab=function for details

  Example: 

        ecg_bna_cfg.fd_rate = 0.005; %set false discovery rate to 0.5%
***

**`ecg_bna_cfg.fdr_method`** - FDR procedure to be used. This can be 'pdep' or 'dep'
  
* 'pdep' - executes the original Bejnamini & Hochberg
             FDR procedure is used, which is guaranteed to be accurate if
             the individual tests are independent or positively dependent
* 'dep'  - the FDR procedure
             described in Benjamini & Yekutieli (2001) that is guaranteed
             to be accurate for any test dependency structure

Example: 

        ecg_bna_cfg.fdr_method = 'pdep';
***
**`ecg_bna_cfg.plot_significant`** - Flag to indicate whether only the significantly different time bins should be plotted. Set to true (1) to plot only the significant difference bins (non-significant bins will be shown as white), set to false (0) to plot all difference bins.

Example:

        ecg_bna_cfg.plot_significant = 1;  
***

### Settings for power spectrogram calculations

**The settings in this and the following sections are required only if 
1. ecg_bna_cfg.analyses contains Rpeak_evoked_TFS and/or Rpeak_evoked_LFP, i.e., ECG related neural analysis should be performed, and 
2. the trial-wise LFP time frequency spectrograms need to be computed. i.e., ecg_bna_cfg.process_LFP = true**

Following settings are used for `ft_freqanalysis` in FieldTrip toolbox, see [ft_freqanalysis](http://www.fieldtriptoolbox.org/reference/ft_freqanalysis/) for more details
***
**`ecg_bna_cfg.tfr.method`** - method for calculating the LFP power spectra
This can be 'mtmconvol' or 'wavelet'. This field will be used as `cfg.method` for ft_freqanalysis

 Examples (use any one):

        ecg_bna_cfg.tfr.method = 'wavelet'; %implements wavelet time frequency transformation (using Morlet wavelets) based on multiplication in the frequency domain.
        ecg_bna_cfg.tfr.method = 'mtmconvol'; %implements multitaper time-frequency transformation based on multiplication in the frequency domain
***
**`ecg_bna_cfg.tfr.foi`** - frequencies of interest (in Hz). This will be used as `cfg.foi` for `ft_freqanalysis`
 
 Examples:

        ecg_bna_cfg.tfr.foi = logspace(log10(2), log10(120), 60); %60 log-spaced frequencies from 2Hz to 120 Hz
        ecg_bna_cfg.tfr.foi = 2:2:100; %Frequencies from 2HZ to 100Hz in a step of 2Hz
***
**`ecg_bna_cfg.tfr.timestep`** - number of lfp samples to step for the sliding time window. This field will be used to define the `cfg.toi` for `ft_freqanalysis`. For example, if a time window of -0.5s to +0.5s from an event onset has to be analysed and `ecg_bna_cfg.tfr.timestep = 25`, then `cfg.toi = -0.5:25*ts:0.5`, where ts is the sampling time of LFP signal. 
 
 Example:

        ecg_bna_cfg.tfr.timestep  = 25; % the sliding time window steps by an amount equal to 25 lfp samples.
        ecg_bna_cfg.tfr.timestep  = 50; % the sliding time window steps by an amount equal to 50 lfp samples. 
***
**`ecg_bna_cfg.tfr.width`** - width of the wavelets in number of cycles. **(For method = 'wavelet', Ignored for 'mtmconvol')**

  Making the value smaller will increase the temporal resolution at the expense of frequency resolution and vice versa. 
  Wavelet duration = width / F / pi (F = frequency), i.e., wavelet duration decreases with frequency
  For example, if width = 6, and considered frequency F = 30 Hz, wavelet duration = 6/30/pi = 0.0637 s

  Example: 

        ecg_bna_cfg.tfr.width = [];
        if strcmp(ecg_bna_cfg.tfr.method, 'wavelet')
            ecg_bna_cfg.tfr.width       = 6; %wavelet of width 6 cycles 
        end 
***
**`ecg_bna_cfg.tfr.taper`** - taper (single or multiple) to be used. This field will be used as `cfg.taper` when `cfg.method = 'mtmconvol` for  `ft_freqanalysis`. **(To be used only when `ecg_bna_cfg.tfr.method = 'mtmconvol';`, leave empty for 'wavelet')**

Taper can be 'dpss', 'hanning' or many others

* 'hanning' - conventional single taper
* 'dpss'    - multiple tapers based on discrete prolate spheroidal sequences (DPSS), also known as the Slepian sequence

 Example: 

        ecg_bna_cfg.tfr.taper           = [];
        if strcmp(ecg_bna_cfg.tfr.method, 'mtmconvol')
            ecg_bna_cfg.tfr.width       = 'hanning'; % use a conventional single taper
        end
***
**`ecg_bna_cfg.tfr.tapsmofrq`** - the width of frequency smoothing in Hz (= fw). Note that 4 Hz smoothing means plus-minus 
  4 Hz, i.e. a 8 Hz smoothing box. This field should be a vector of size 1 x numfoi. 

  **(Used only when `ecg_bna_cfg.tfr.method = 'mtmconvol'`, Leave empty for ecg_bna_cfg.tfr.method= 'wavelet')**

  Example: 

        ecg_bna_cfg.tfr.tapsmofrq       = [];
        if strcmp(ecg_bna_cfg.tfr.method, 'mtmconvol')
            ecg_bna_cfg.tfr.tapsmofrq  = 0.4 *cfg.foi; % the smoothing will increase with frequency.
        end
***
**`ecg_bna_cfg.tfr.t_ftimwin`** - length of the sliding time-window in seconds (= tw). Should be vector of size (1, numel(ecg_bna_cfg.tfr.foi)). Following relation must hold: 

  K = 2*tw*fw-1, where K is required to be larger than 0,  K is the number of tapers applied
  
  **(Used only when `ecg_bna_cfg.tfr.method = 'mtmconvol'`, Leave empty for ecg_bna_cfg.tfr.method= 'wavelet')**

  Example usage:
  
        ecg_bna_cfg.tfr.t_ftimwin       = [];
        if strcmp(ecg_bna_cfg.tfr.method, 'mtmconvol')
            ecg_bna_cfg.tfr.tapsmofrq  = 5./cfg.foi; % 5 cycles per window. window length decreases with frequency
        end
***
### Settings for detection of noisy trials
***

**1. Noise detection based on LFP raw amplitude thresholding**

A trial is rejected if N consecutive LFP sample amplitudes are beyond a specified threshold. Threshold is defined as and K standard deviations from mean LFP amplitude across a whole session, i.e., T_amp = mean(LFP) + K.std(LFP), where N and K are specified in the settings as ecg_bna_cfg.noise.amp_N and ecg_bna_cfg.noise.amp_thr respectively. 

**2. Noise detection based on LFP trial standard deviation thresholding**

A trial is rejected if the LFP amplitude standard deviation for that trial is greater than or equal to K times the LFP standard deviation for the whole session, where K is specified in the settings as ecg_bna_cfg.noise.std_thr. 

**3. Noise detection based on LFP differential amplitude thresholding**

A trial is rejected if N consecutive samples of LFP differential amplitude are beyond a specified threshold. Threshold is defined by the mean and standard deviation of LFP differential amplitude across a whole session as T_diff = mean(diff_LFP) + K.std(diff_LFP), where N and K are specified in settings as ecg_bna_cfg.noise.diff_N and ecg_bna_cfg.noise.diff_thr respectively. 

**4. Noise detection based on LFP spectral power thresholding**

A trial is rejected if in the LFP time frequency spectrogram,  at least half of the frequency bins have spectral power greater than a threshold for any time bin of that trial. The threshold is defined by the mean and standard deviation of LFP spctral power across different frequency bins for the whole session. i.e., T_pow(f) = mean(LFP_pow(f)) + K.std(LFP_pow(f)), where K is specified in the settings as ecg_bna_cfg.noise.pow_thr. 
***
**`ecg_bna_cfg.noise.detect`** - whether or not to apply noise rejection. Set to zero to accept all completed trials. Set to 1 to run the noise trial detection methods. 

Examples (use any one): 

        ecg_bna_cfg.noise.detect = 1; % detect noisy trials and reject them from analysis
        ecg_bna_cfg.noise.detect = 0; % use all completed trials for analysis
***
**`ecg_bna_cfg.noise.methods`** - methods to be used for noisy trial detection (for future use). Can be 'amp', 'std', 'diff', 'pow'. Currently all methods are applied, so ignore. 

* 'amp' - Noise detection based on LFP raw amplitude thresholding
* 'std' - Noise detection based on LFP trial standard deviation thresholding
* 'diff' - Noise detection based on LFP differential amplitude thresholding
* 'pow' - Noise detection based on LFP spectral power thresholding

Example: 
       
        ecg_bna_cfg.noise.methods = {'amp', 'std', 'diff', 'pow'};
***
**`ecg_bna_cfg.noise.amp_thr`** - number of standard deviations from LFP amplitude mean to be considered for LFP amplitude thresholding

Example:

        ecg_bna_cfg.noise.amp_thr = 6;
***
**`ecg_bna_cfg.noise.amp_N`** - number of consecutive LFP amplitude samples beyond threshold to be considered for detecting a noisy trial

Example:

        ecg_bna_cfg.noise.amp_N = 10;
***
**`ecg_bna_cfg.noise.std_thr`** - number of standard deviations of a trial LFP w.r.t LFP std of all trials to consider a trial to be noisy

Example:

        ecg_bna_cfg.noise.std_thr = 4;
***
**`ecg_bna_cfg.noise.diff_thr`** - number of standard deviations from LFP differential amplitude mean to be considered for LFP differential amplitude thresholding

Example:

        ecg_bna_cfg.noise.diff_thr = 6;
***
**`ecg_bna_cfg.noise.diff_N`** - number of consecutive LFP differential amplitude samples beyond threshold to be considered for marking  a noisy trial

Example: 

        ecg_bna_cfg.noise.diff_N = 10;
***
**`ecg_bna_cfg.noise.pow_thr`** - number of standard deviations from mean LFP spectral power to be considered for LFP spectral power thresholding

Example:

        ecg_bna_cfg.noise.pow_thr = 4;
***
**`ecg_bna_cfg.noise.plottrials`** - whether to plot single trial LFP amplitude, differential amplitude and time frequency spectrogram. Set to 0 for not plotting the single trials and 1 otherwise (consumes a lot of time if single trials are plotted). 

Example: 

        ecg_bna_cfg.noise.plottrials = 0;
***
### Settings used for baseline power normalization
***
**`ecg_bna_cfg.baseline_ref_state`** - ID of the reference state around which baseline should be considered, see  `lfp_tfa_global_define_states`
 
 Examples:
 
       ecg_bna_cfg.baseline_ref_state = lfp_tfa_states.CUE_ON; %considers cue onset as the reference state for baseline period
       ecg_bna_cfg.baseline_ref_state = ''; %consider the whole trial period for baseline
***
**`ecg_bna_cfg.baseline_ref_period`** - time period of interest relative to onset of baseline_ref_state for baseline power calculation. If ecg_bna_cfg.baseline_ref_state = '', ecg_bna_cfg.baseline_ref_period is set to 'trial' indicating that the complete trial period will be used for baseline power calculation. Otherwise, the user needs to set a time period to be considered relative to onset of baseline_ref_state 

  Example usage:

        if isempty(ecg_bna_cfg.baseline_ref_state)
            % complete trial period starting from the onset of 
            % ecg_bna_cfg.trialinfo.start_state + ecg_bna_cfg.trialinfo.ref_tstart to the onset of 
            % ecg_bna_cfg.trialinfo.end_state + ecg_bna_cfg.trialinfo.ref_tend will be used for baseline power calculation
	        ecg_bna_cfg.baseline_ref_period = 'trial';
        else
            % Consider the time period -0.5 s to -0.1 s from the onset of 
            % baseline_ref_state (i.e., if ecg_bna_cfg.baseline_ref_state = lfp_tfa_states.CUE_ON, time period from -0.5 s 
            % to -0.1s from the cue onset is considered as baseline period)
	        ecg_bna_cfg.baseline_ref_period = [-0.5 -0.1]; 
        end
***
**`ecg_bna_cfg.baseline_perturbation`** - which perturbation blocks to be considered for baseline power calculation. If only pre-injection or only post-injection block are analysed, baseline power is calculated from the analysed perturbation block. If both pre- and post-injection blocks are analysed, the perturbation block(s) to be used for baseline power calculation should be set in this field. 

  Example:
  
          ecg_bna_cfg.baseline_perturbation = 0; %only perturbation block 0 (pre-injection) is used for baseline power calculation    
          ecg_bna_cfg.baseline_perturbation = [0, 2]; %combines perturbation blocks 0 (pre-injection) and 2 (post-injection), but is not recommended since it does not help in comparing the pre- and post-injection effects
          ecg_bna_cfg.baseline_perturbation = [2, 3]; %combines perturbation blocks 2 and 3 (post-injection)
***
**`ecg_bna_cfg.baseline_use_choice_trial`** - whether to consider choice (1) or instructed trials (0) in baseline power  calculation. If only instructed or only choice trials are analysed, the analysed choice will be used for baseline power. If both instructed and choice trials are analysed, which choice(s) of trials to be used for baseline power should be specified in this field. 

  Example usage: 
        ecg_bna_cfg.baseline_use_choice_trial = 0; consider only instructed trials
        ecg_bna_cfg.baseline_use_choice_trial = 1; consider only choice trials  
        ecg_bna_cfg.baseline_use_choice_trial = [0, 1]; consider both instructed and choice trials

***

**`ecg_bna_cfg.baseline_method`** - method to be used for baseline normalization. This field can take values 'zscore', 'relchange', 'subtraction', or 'division'

* 'zscore' - computes Z-score for each time freq bin
            
  * Z(t,f) = (P(t, f) - mu_P(f)) / (sigma_P(f))

* 'relchange' - relative power change w.r.t. the baseline power
        
   * P_norm(t,f) = (P(t, f) - mu_P(f)) / (mu_P(f))

* 'subtraction' - absolute increase in power w.r.t. the baseline
    
   * P_norm(t,f) = (P(t, f) - mu_P(f))
        
* 'division' - relative increase in power w.r.t. the baseline
    
   * P_norm(t,f) = (P(t, f)) / (mu_P(f))

Example:

        ecg_bna_cfg.baseline_method = 'zscore';

***
