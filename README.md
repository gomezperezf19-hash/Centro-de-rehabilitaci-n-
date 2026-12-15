from django.conf import settings
from django.contrib.auth.models import AbstractUser
from django.db import models
from django.utils import timezone

class User(AbstractUser):
    class Role(models.TextChoices):
        ADMIN = "ADMIN", "Administración"
        RECEPTION = "RECEPTION", "Recepción"
        PHYSIO = "PHYSIO", "Fisioterapeuta"
        PATIENT = "PATIENT", "Paciente"
    role = models.CharField(max_length=12, choices=Role.choices, default=Role.PATIENT)

class Patient(models.Model):
    # Usar solo datos ficticios durante el desarrollo.
    first_name = models.CharField(max_length=100)
    last_name = models.CharField(max_length=100)
    document_type = models.CharField(max_length=20, blank=True)
    document_number = models.CharField(max_length=40, blank=True, db_index=True)
    birth_date = models.DateField(null=True, blank=True)
    phone = models.CharField(max_length=30, blank=True)
    email = models.EmailField(blank=True)
    emergency_contact = models.CharField(max_length=150, blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    created_by = models.ForeignKey(settings.AUTH_USER_MODEL, null=True, blank=True, on_delete=models.SET_NULL, related_name="patients_created")

    def __str__(self):
        return f"{self.first_name} {self.last_name}"

class ClinicalRecord(models.Model):
    patient = models.OneToOneField(Patient, on_delete=models.PROTECT, related_name="clinical_record")
    reason_for_consultation = models.TextField(blank=True)
    medical_history = models.TextField(blank=True)
    current_condition = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

class Evaluation(models.Model):
    patient = models.ForeignKey(Patient, on_delete=models.PROTECT, related_name="evaluations")
    physiotherapist = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.PROTECT, related_name="evaluations")
    evaluation_date = models.DateField(default=timezone.localdate)
    subjective = models.TextField(blank=True)
    objective = models.TextField(blank=True)
    range_of_motion = models.TextField(blank=True)
    muscle_testing = models.TextField(blank=True)
    special_tests = models.TextField(blank=True)
    functional_assessment = models.TextField(blank=True)
    goals = models.TextField(blank=True)
    plan = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

class Evolution(models.Model):
    patient = models.ForeignKey(Patient, on_delete=models.PROTECT, related_name="evolutions")
    physiotherapist = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.PROTECT, related_name="evolutions")
    session_date = models.DateTimeField(default=timezone.now)
    intervention = models.TextField()
    patient_response = models.TextField(blank=True)
    progress = models.TextField(blank=True)
    next_plan = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

class Consent(models.Model):
    patient = models.ForeignKey(Patient, on_delete=models.PROTECT, related_name="consents")
    title = models.CharField(max_length=180)
    content_version = models.CharField(max_length=40)
    accepted_at = models.DateTimeField(null=True, blank=True)
    patient_name_confirmation = models.CharField(max_length=180, blank=True)
    professional = models.ForeignKey(settings.AUTH_USER_MODEL, null=True, on_delete=models.PROTECT, related_name="consents")
    document_file = models.FileField(upload_to="consents/%Y/%m/", blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

class Appointment(models.Model):
    class Status(models.TextChoices):
        REQUESTED = "REQUESTED", "Solicitada"
        CONFIRMED = "CONFIRMED", "Confirmada"
        COMPLETED = "COMPLETED", "Atendida"
        CANCELLED = "CANCELLED", "Cancelada"
    patient = models.ForeignKey(Patient, on_delete=models.PROTECT, related_name="appointments")
    physiotherapist = models.ForeignKey(settings.AUTH_USER_MODEL, null=True, blank=True, on_delete=models.PROTECT, related_name="appointments")
    starts_at = models.DateTimeField()
    reason = models.CharField(max_length=250, blank=True)
    status = models.CharField(max_length=12, choices=Status.choices, default=Status.REQUESTED)
    created_at = models.DateTimeField(auto_now_add=True)

class AuditEvent(models.Model):
    actor = models.ForeignKey(settings.AUTH_USER_MODEL, null=True, on_delete=models.SET_NULL)
    action = models.CharField(max_length=80)
    object_type = models.CharField(max_length=80)
    object_id = models.CharField(max_length=64)
    occurred_at = models.DateTimeField(auto_now_add=True)
    # No guardar contraseñas, tokens ni contenido clínico dentro de este registro.
    summary = models.CharField(max_length=250, blank=True)

    class Meta:
        ordering = ["-occurred_at"]
        
