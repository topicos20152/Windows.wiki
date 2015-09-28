In this page you'll find the documentation for the model classes in this project.

### User
* [`string`] **UserName**: 
* [`string`] **SigaaUUID**: 
* [`string`] **Name**:

### Course
* [`string`] **Title**: 

### CourseUser
* [`Course`] **Course**: 
* [`User`] **User**: 

### Task
* [`string`] **Status**: 
* [`DateTime`] **DeliveryDate**: 
* [`string`] **Title**: 
* [`string`] **Description**: 
* [`int`] **Score**: 
* [`string`] **Attachment**: 
* [`Course`] **Course**: 

### TaskDeliver
* [`Task`] **Task**:
* [`DateTime`] **DeliveryDate**: 
* [`string`] **Status**