![](https://github.com/prasanjeetd/RSVP/blob/master/RSVP.jpg) 

The problem that we are facing for RSVP is that when we **allocate or unallocate Volunteers** from **TeamPersonnel** Table then the same updates should reflects to Calendar RSVP table also. But the TeamPersonnel Table is used from several hidden places like from Code, SQL Objects, Workflows, etc. So we don't know the exact number of places from where this table is affected. In such a scenario it becomes very difficult to set RSVP because of Unknown number of places. 

All the updates to TeamPersonnel Table i.e., Inserted and Deleted is used for allocate and unallocate Volunteers.
So it means we can use a wrapper for this table atleast for Insert and Delete command. Therefore to create this wrapper we need to create Trigger on this Table. But we also need to call API for Allocate and Unallocate Volunteer.So normal trigger from SQL would not serve our purpose. 

Microsoft provide with the facility of creating CRL Objects like Stored Procedure, Trigger etc. So we can use CLR trigger which is .Net assembly for SQL Server.  So being .Net we could able to call API for Allocate and Unallocate Volunteers API. Then within these APIs we can Set RSVP response for Volunteer.

**Similar approach could be use with the player also.**

**Pros:**
* It is safe wrapper for the TeamPersonnel table for all Inserted and Deleted records
* We can therefore call APIs for Allocate and UnAllocate Volunteers which set RSVP responses for Volunteer

**Cons:**
* It is database specific
* We are using Assembly in SQL Server 
* Triggers are slow

Notes:
Trigger are slow but according to my knowledge TeamPersonnel is not a POS table which has very frequent updates. So we can use trigger for this table.




