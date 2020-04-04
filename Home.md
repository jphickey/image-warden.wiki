This project is very early in development, and at this stage still very much refining how it needs to work.  The idea grew because none of the existing tools (at least out of the set I've experimented with) supported my photo workflow very well.

This wiki page is currently a collection of thoughts that will drive the development of the tool.

## Problem 

After a photo session or trip, the contents of my memory card(s) need to be downloaded to a PC for further processing (maybe) or just general archival.  There are plenty of tools that do this import job, but none that seem take into account the larger problem:

- a big archive of photo files collected over time (1000's of GB)
- mixture of different camera bodies, JPG and RAW SOOC file types, possibly BOTH types for a single image on different SD cards (i.e. dual-slot camera body)
- Full size images (36MP+) that are too large and unwieldy for fast image browsing or viewing, even on modern-ish PC hardware.
- the archive also needs to be backed up in a way where the orginals can be located at some point in the future


## Concept of operations - Import

The proposed flow is as follows:

- After a photo shoot, connect memory card to PC, Run an import tool to copy files to the archive in the PC
- The resulting output collection should be generally compatible with various photo management software (e.g. digikam) for further management - accept/reject flagging, duplicate and near-duplicate filtering, tagging, etc.

__Requirements:__
- Import tool must automatically recognize and skip files that have already been seen, _even if they do not exist in the archive_ as the file may have been a reject/deleted, or renamed.  DO NOT RE-IMPORT REJECTED PHOTOS.
- It must also recognize and smartly handle the presence of the same image but in a different format (RAW+JPG).  This should be evident in the metadata embedded in the image.

__For new files (images not seen before in any format):__
- Generate a "proof" copy of the image (size-reduced) for fast organizing/viewing
    - Approximately 6MP or so is fast to load by most viewers
    - Target about 1-2 MB file size (as opposed to 40-50 MB RAW file size)
    - Proofs are consistent JPG format for compatibilty with tools that may not support RAW files
    - The proof should be good enough for small prints (4x6) or social media/screen use.
    - Should be able to keep decades of photos on a single proof archive
- Keep the full-sized original in a separate archive
    - The full-sized copy is still needed for larger prints or any real photo work
    - There may be more than one "original" for every proof (e.g. RAW+JPG)
    - Full sized archives can quickly fill hard drives, so the full size archive
      needs to be separate from the proof archive.
    - Archives should be backed up to a offline media, ideally a passive media and 
      multiple different copies/discs.
- IMPORTANT: The proof should be linked to the archive file within its metadata
    - Should indicate details on the original file(s) existence so they can be 
      located from an original archive or backup when viewing a proof.
    - When backups are made to offline media, the volume ID of the backup should
      also be linked in the meta data of the proof copy.

__For new formats (images seen before in a different format, e.g. RAW+JPG):__
- This can usually be identified by the file name and metatags within the image file
- For instance, the same camera body (make+serial#) and same timestamp and/or camera-
  assigned serial number.
- Should also be identifiable by generating an image fingerprint of the data, but due
  to differences in the way RAW/JPG is processed by different renderers this is likely
  not a reliable method.
- These files will just be linked to the _existing_ proof copy from the previous import.
    - proofs are always JPG but can be generated from either JPG or RAW camera files
    - prefer to generate the proof from JPG, as it takes into account the camera render
      settings for white balance and other items.

__For images which have been seen before in the same format:__
- Do not re-import at all.
- Must not rely on the mere presence/absence of a file in the archive for this
    - The image may have been imported, rejected, and deleted.
    - The image file, (Either in the archive or on the source) could have been renamed
- Instead can keep a persistent DB of SHA256 hashes of the RGB data
    - SHA256 sum of the RGB data (NOT incl. meta tags) should be consistent even if the
      file is renamed or tags are changed by photo management software.
    - 

__IN ALL CASES:__
- When generating a proof, some extra image analysis can be done to help assist in the
  post processing/organizational steps that follow
- Many images might be rejects for reasons which can be algorithmically checked:
    - Bad lighting, over/under exposed.  Can compute a histogram and flag if it is
      weighted to one side or the other.
    - Motion Blur/Bad focus.  Can execute a contrast detection and flag if very low.
- Any algorithmic check would only "flag" or pre-categorize the image upon import.
    - Human review is the only thing that determines accept/reject
- If rejected, should also delete the proof + originals too
    - No need to keep these occupying storage and backup space if they are rejects
    - Also need to clean up cases with multiple images of the same/similar scene;
      pick the best composition(s) to preserve and delete the rest.

## Concept of operations - Backup

After the initial import and filtering, the collection of photos needs to be backed up.

- Backing up to large/writable volumes like an external HDD is simple - as long as the volume is big enough, just use `rsync` or any other backup tool for day to day operations.
- For longer term preservation, preference is for offline passive media, such as DVD/BD-R, or maybe tape (?).
- Especially for DVD, Archive of full-size original files will need to be split across many discs.
- Only the original camera files really need to be on optical/offline media for long term storage.  The proofs can always be regenerated if the originals exist.  
    - the proof archive is also easier to backup using a normal/typical daily backup scheme, as it is much smaller.

__Requirements:__
- Should be to fill the discs as much as practical (don't unnecessarily waste media)
- Cross referencing: Any time a new backup volume is created containing original image files, the the metadata of the corresponding proof images should be updated with pointers to the volume ID so the original files can be located.
- Number of backups: Original files worth keeping should be on more than one physical disc, in case of disc failure.
- Once a file is known to be in at least several permanent backups (e.g. >3) then it can (potentially) be removed from the PC to recover HDD space.   Of course this is user choice.
    - When originals are removed from HDD to recover space, the proof images would still be kept for browsing/quick access
    - The proof images have the cross reference so the originals can be quickly located from the offline storage should they become necessary.

