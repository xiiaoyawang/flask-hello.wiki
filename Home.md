Report class is the base class of every report.
1. Logic: if current report is dependent on other reports, run the other reports first. Then run current report and write to output file.

***
def create_log_file(self, bool readonly)  
def final_steps(self): to be overridden by child class  
def set_subreport_flag(self): to be overridden by child class  
def check_subreport(self): return None or subreport name  
def subreport(self, neednewinstance)  
def create_dated_folder(self)  

***
active_opendj_users.py
> python active_opendj_users.py -env dev  