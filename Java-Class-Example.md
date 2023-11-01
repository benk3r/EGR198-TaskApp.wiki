import java.util.Date;
import java.util.List;

public class Folder
{
    string folderName;
    List<Task> Tasks;
}

public class Task
{
    string _id;
    string taskName;
    string description;
    Date dueDate;
    int priority;
}